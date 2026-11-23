# Invoke-DscRunner

<!-- GENERATED FILE - do not edit here. This page is built from the comment-based
     help in source/Public/Invoke-DscRunner.ps1 by scripts/Build-WikiContent.ps1. -->

## Synopsis

Provider-agnostic entry point for the DSC pipeline runner.

## Description

Invoke-DscRunner drives the runner without any hard dependency on Azure DevOps. It
composes three loader-driven lifecycle actions (see Invoke-Action):

  1. Source  — resolve the configuration to a local directory (Local, Git, or a
               custom drop-in / inline scriptblock).
  2. Connect — establish any auth/session before evaluation (None by default,
               AzureDevOps, or a custom drop-in / inline scriptblock).
  3. Compile Datum and run Start-DscRunner over each compiled configuration file.

Every seam is selectable by name (a file under Actions/<Hook>/) or overridden with an
inline [scriptblock], so third parties can plug in bespoke sources and auth providers
without forking the module.

A caller that already has the compiled documents — it builds its per-node configuration
somewhere else — can skip steps 1 and 3 with -ConfigurationFile or -ConfigurationDirectory
(issue #106). The documents are run exactly as a compiled one is: the same pre-parse Pipeline
Rules, the same per-resource loop, conditions, dependsOn/notify ordering, lifecycle scripts,
reference()/using(), report and exit code. Three things differ, and all three are properties
of not having a hierarchy rather than of the runner:

  * The node name is the document's file name, without its extension — the same rule the
    compiled path uses, since the compile names each file after its node. -NodeName overrides
    it for a single document.
  * PipelineRunnerSettings come from -RunnerSettings. There is no Datum.yml to read them
    from, and they are deliberately not read out of the document itself.
  * The capability policy does not apply: it decides what a resource may do from the layer its
    file sits in, and a passthrough document has no layers. That has to be declared, not
    inferred, so -BypassDatumPolicy is REQUIRED for a passthrough run - and it is refused
    outright, switch or no switch, when the documents have a governed configuration behind them.

A passthrough document is code in exactly the same sense a compiled one is — see
docs/trust-model.md. It must come from somewhere reviewed.

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `Source` | `String` | No | Name of the Source action (a file under Actions/Source/). Default: 'Local'. |
| `SourceAction` | `ScriptBlock` | No | Inline Source action scriptblock. Takes precedence over -Source. |
| `SourceContext` | `Hashtable` | No | Hashtable passed to the Source action (for example @{ Url = ... } for Git or @{ Path = ... } for Local). If -ConfigurationSourcePath is supplied it is merged in as the 'Path' (and, for Git, 'Url') key. |
| `ConfigurationSourcePath` | `String` | No | Convenience: a local directory or git URL. Populates the Source context. |
| `ConfigurationRevision` | `String` | No | Convenience: the branch, tag, or commit to pin a remote configuration to. Populates the Source context's 'Revision' key, which the Git source action passes to Clone-Repository. Supplying a full 40-character commit SHA makes the pin exact - the clone's HEAD is verified against it. Ignored by source actions that do not clone. |
| `ConfigurationFile` | `String[]` | Yes | One or more configuration documents to run as they are, skipping the Datum compile (#106). Each must be a .yml, .yaml or .json document of the shape the compile produces: flat, with composites already expanded and no PipelineRunnerSettings block. They are run in the order given, and each document's file name (without its extension) is its node name. Mutually exclusive with the Source parameters and with -ConfigurationDirectory. |
| `ConfigurationDirectory` | `String` | Yes | A directory of configuration documents to run as they are, skipping the Datum compile (#106). Every .yml, .yaml and .json file directly in it is run, in name order; the directory is not searched recursively, and the sidecar files the runner itself writes (<node>.report.json, <node>.state.json, <node>.rsop.json, <node>.provenance.json) are skipped so a directory that has also been used as a -ReportPath does not feed last run's report back in. Mutually exclusive with the Source parameters and with -ConfigurationFile. |
| `RunnerSettings` | `Hashtable` | No | Passthrough runs only. The PipelineRunnerSettings a compiled run would have taken from Datum.yml: Engine, DSCResourceVersion, AllowExecutionScripts, Reboot, Target and Report. Every key is optional and the runner's defaults apply when it is omitted, so a passthrough run with no settings behaves exactly as a compiled run whose configuration declared none. The settings are not read from the document. A compiled document has no PipelineRunnerSettings block by design, and whether a configuration may run unconstrained lifecycle scripts (AllowExecutionScripts) is a decision for whoever starts the run — a document that could grant it to itself would not be a decision at all. |
| `NodeName` | `String` | No | Passthrough runs only, and only for a single document. The node name, when the document's file is not named after its node. It is the NodeName on every result row, what nodeName() returns, and what the report files are named after (<node>.csv, <node>.report.json), so it is validated as a file name by the same rule the compile applies to a Datum node name. Omit it and the node name is the document's file name without its extension - the same rule the compiled path uses. It cannot be combined with -ConfigurationDirectory, or with several -ConfigurationFile paths, because a node name belongs to one node: name those files after their nodes instead. |
| `Connect` | `String` | No | Name of the Connect action (a file under Actions/Connect/). Default: 'None'. |
| `ConnectAction` | `ScriptBlock` | No | Inline Connect action scriptblock. Takes precedence over -Connect. |
| `ConnectContext` | `Hashtable` | No | Hashtable passed to the Connect action. |
| `CacheDirectory` | `String` | No | Directory Datum compiles into. When omitted, the generic PIPELINERUNNER_CACHE_DIRECTORY environment variable is used (with AZDODSC_CACHE_DIRECTORY honoured as a back-compat alias); failing that, a new temporary directory is created. Replaces the old AZDODSC_CACHE_DIRECTORY hard requirement. A passthrough run compiles nothing, so it neither needs nor accepts one. |
| `Mode` | `String` | No | 'Test' (default) evaluates each resource and reports drift. 'Set' also applies changes. 'DryRun' validates the configuration and works out what would run without calling an engine, connecting to a target, resolving a credential or running the Connect action; it returns (and, with -ReportPath, writes to <node>.rsop.json) the resultant configuration for each node. |
| `ReportPath` | `String` | No | Optional directory to write the per-configuration CSV report into. |
| `Engine` | `String` | No | Name of the execution engine action (a file under Actions/Engine/). 'DscV2' (default) wraps Invoke-DscResource; 'DscV3' drives dsc.exe. 'Auto' opts in to detection, choosing DscV3 when the dsc executable is present (or the version hint asks for it) and DscV2 otherwise. When -Engine is not passed explicitly, the configuration's PipelineRunnerSettings drive selection: an 'Engine' key names the engine, otherwise the back-compat 'DSCResourceVersion' major version maps (2.x -> DscV2, 3.x -> DscV3). For a passthrough run those settings are the ones given in -RunnerSettings. |
| `EngineVersion` | `String` | No | Optional resource version hint used to bias 'Auto' engine selection by major version (major >= 3 selects DscV3, major 2 selects DscV2). Ignored unless -Engine is 'Auto'. |
| `EngineAction` | `ScriptBlock` | No | Inline engine scriptblock. Takes precedence over -Engine. |
| `ReportAction` | `ScriptBlock` | No | Inline reporter scriptblock. After each compiled file it receives a context hashtable whose Document key holds that file's report document (schema version, counts, and one entry per resource), in addition to any reporters named in PipelineRunnerSettings.Report.Reporters. A reporter that throws is reported as an error and does not change the run's result. |
| `FailOnError` | `SwitchParameter` | No | _Undocumented._ |
| `KeepTemporaryDirectory` | `SwitchParameter` | No | Leave any temporary directory the runner created (a clone, or a fallback cache directory) on disk after the run instead of deleting it. Useful when debugging a compile failure. Directories supplied by the caller are never deleted, with or without this switch. |
| `PolicyPath` | `String` | No | A capability policy file that says what each layer of the configuration may use (Target actions, engines, execution scripts, Datum script blocks). A layer is decided by a file's path in the configuration. Normally this is not needed: the policy is the file Policy.yml at the root of the configuration, beside Datum.yml, and is used when it is there. -PolicyPath names a different file, which then wins. A configuration file that breaks the policy does not start, and every violation is named. See docs/capability-policy.md. A passthrough configuration (-ConfigurationFile / -ConfigurationDirectory) has no layers for a policy to be decided over, so supplying this with one is an error rather than a policy that quietly enforces nothing. Such a run declares the step outside the policy with -BypassDatumPolicy instead. |
| `RequirePolicy` | `SwitchParameter` | No | Fail when there is no capability policy: no Policy.yml in the configuration and no -PolicyPath. Refused for a passthrough configuration, for the reason given under -PolicyPath. A pipeline that sets this is saying every run must be governed, which a passthrough run cannot be - so the two are deliberately incompatible. |
| `BypassDatumPolicy` | `SwitchParameter` | No | Passthrough runs only, and required for them. Declares that this run steps outside the capability policy mechanism. A policy says what each LAYER of a configuration may use and a layer is decided by where a file sits in the Datum hierarchy, so a passthrough document cannot be held to one. Rather than let that be inferred from the absence of layers - which would make choosing passthrough a quiet way out of the policy - the caller declares it, and the run records it: a warning naming the bypass, and PolicyBypassed on every node's result and report document. It grants no exception. When a Datum definition file and a policy sit together above the documents, the configuration is governed and the run is refused with or without this switch; run it through the Datum path instead, where the policy applies. The switch declares that there is no policy to step outside of, not permission to step outside one that exists. It is refused on the Datum path, where every resource has a layer and the policy applies. |

## Examples

### Example 1

```powershell
Invoke-DscRunner -ConfigurationSourcePath 'C:\config' -Mode Test
Runs against a local directory with no authentication (Source: Local, Connect: None).
```

### Example 2

```powershell
Invoke-DscRunner -Source Git -SourceContext @{ Url = $repo; Token = $pat } `
                 -Connect AzureDevOps -ConnectContext @{ OrganizationName = 'MyOrg'; AuthenticationType = 'PAT'; PATToken = $pat }
```

### Example 3

```powershell
Invoke-DscRunner -ConfigurationSourcePath 'C:\config' -ConnectAction {
    param($Context) Connect-MyPlatform -Token $Context.Token
}
```

### Example 4

```powershell
Invoke-DscRunner -ConfigurationFile 'C:\out\SRV-APP-01.yml' -BypassDatumPolicy -Mode Test
Runs one document the caller already has, with no Datum compile. The node is 'SRV-APP-01'.
-BypassDatumPolicy is required: it declares that this run steps outside the capability policy.
```

### Example 5

```powershell
Invoke-DscRunner -ConfigurationFile 'C:\tmp\rendered.yml' -NodeName 'SRV-APP-01' -BypassDatumPolicy -Mode Test
Runs a document whose file is not named after its node - the run, its results and its report
are all for 'SRV-APP-01'.
```

### Example 6

```powershell
Invoke-DscRunner -ConfigurationDirectory 'C:\out' -BypassDatumPolicy -RunnerSettings @{ Engine = 'DscV3'; Reboot = 'Ignore' } -Mode Set
Runs every document in a directory, with the settings a compiled run would have read from
Datum.yml's PipelineRunnerSettings block.
```


