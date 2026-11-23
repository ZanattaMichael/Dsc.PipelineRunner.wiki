# Get-DscCapabilityPolicyReport

<!-- GENERATED FILE - do not edit here. This page is built from the comment-based
     help in source/Public/Get-DscCapabilityPolicyReport.ps1 by scripts/Build-WikiContent.ps1. -->

## Synopsis

Reports what a configuration's capability policy permits, and which layer each file and each
resource declaration falls in, without compiling or running anything.

## Description

A capability policy (see docs/capability-policy.md) says what each layer of a configuration may
use. It is enforced against a compiled configuration, which means the first time most people see
a policy work is when it stops a run. This command is the other way round: it reads the policy and
the configuration's files and prints what the policy means, before it bites.

It answers three questions:

  * **What does the policy permit?** Every layer, its path patterns, and the effective rule for
    every capability - including the ones the layer does not list, where the policy's `Default`
    decides. A capability a layer leaves out is shown as what it actually resolves to, not as a
    blank.
  * **Which layer owns what?** Every data file in the configuration with the layer the policy
    attributes it to, the entries of `Datum.yml`'s `ResolutionPrecedence` with their layers, and
    every resource the files declare with the layer(s) that declare it.
  * **Is the policy doing anything?** Findings for the ways a policy ends up quietly ineffective
    or quietly total: a layer whose `Paths` match no file, a file no layer claims, a layer that
    may use a remote Target but is allowed no remote computer to reach, a layer that may declare
    no resource type at all, `Default: Allow`, and any declaration the policy would refuse.

Nothing is compiled, no node is resolved and no resource is run, so this is safe to run in a pull
request, in a pre-commit hook or against a configuration that does not yet work.

**It is advisory.** The report reads the layer files; it does not perform Datum's merge. It does
not know the resolution precedence, the lookup options, conditions or composite expansion, so a
resource it shows as allowed can still be refused at run time - most often because a second layer
also declares it and least privilege then applies both layers' permissions. The authoritative
check is the run (`Invoke-DscRunner`), which judges the compiled file against the provenance
record. Treat a clean report as "nothing obviously wrong", not as "this will run".

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `ConfigurationPath` | `String` | Yes | The configuration root: the folder that holds `Datum.yml`, and `Policy.yml` beside it. |
| `PolicyPath` | `String` | No | A policy file to report on instead of the configuration's own `Policy.yml`, as a pipeline that imposes its own policy would supply with `Invoke-DscRunner -PolicyPath`. |
| `RequirePolicy` | `SwitchParameter` | No | Fail when the configuration has no policy, instead of reporting that it has none. |
| `AsText` | `SwitchParameter` | No | Return the report as lines of text for a person to read, instead of an object. |

## Examples

### Example 1

```powershell
Get-DscCapabilityPolicyReport -ConfigurationPath ./config -AsText

Prints the layers, their capabilities, the file-to-layer mapping and the findings.
```

### Example 2

```powershell
$report = Get-DscCapabilityPolicyReport -ConfigurationPath ./config
if ($report.HasError) { $report.Findings | Where-Object Severity -EQ 'Error' }

Fails a pull-request pipeline on a policy that denies something the configuration declares, or on
a file that belongs to no layer.
```

### Example 3

```powershell
(Get-DscCapabilityPolicyReport -ConfigurationPath ./config).Layers |
    Select-Object Name, FileCount -ExpandProperty Capabilities

What each layer may use, and how many files it owns.
```


