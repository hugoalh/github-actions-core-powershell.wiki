## `Export-GitHubActionsArtifact`

> **🧪 Experimental:** This is in testing, maybe available in the latest version and/or future version.

> **🔘 NodeJS Wrapper:** This dependents and requires NodeJS to execute.

- **Type:** Function
- **In Version:** >= v0.5.0
- **Alias:**
  - `Save-GitHubActionsArtifact`

### Description

```ps1
# Parameter Set: LiteralPath
Export-GitHubActionsArtifact [-Name] <String> -LiteralPath <String[]> [-BaseRoot <String>] [-ContinueOnIssue] [-RetentionTime <Byte>]

# Parameter Set: Path (Default)
Export-GitHubActionsArtifact [-Name] <String> [-Path] <String[]> [-BaseRoot <String>] [-ContinueOnIssue] [-RetentionTime <Byte>]
```

Export artifact to persist data and/or share with another job in the same workflow.

### Parameter

#### `BaseRoot`

**\[Optional\]** `<String>` A (literal) path that denote the base root directory of the files for control files structure.

- **Parameter Set:**
  - LiteralPath
  - Path
- **Default Value:**
  ```ps1
  $Env:GITHUB_WORKSPACE
  ```
- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Root`

#### `ContinueOnIssue`

**\[Optional\]** `<Switch>` Whether the export should continue in the event of files fail to export; If not set and issue is encountered, export will stop and queued files will not export; The partial artifact availables which include files up until the issue; If set and issue is encountered, the issue file will ignore and skip, and queued files will still export; The partial artifact availables which include everything but exclude issue files.

- **Parameter Set:**
  - LiteralPath
  - Path
- **Position:** Named
- **Accept Pipeline Input By Property Name:** True ✔
- **Alias:**
  - `ContinueOnError`

#### `LiteralPath`

`<String[]>` Absolute and/or relative literal path to the file that need to export as artifact.

- **Parameter Set:** LiteralPath
- **Position:** Named
- **Accept Pipeline Input:** True ✔
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `LiteralFile`
  - `LiteralFiles`
  - `LiteralPaths`
  - `LP`
  - `PSPath`
  - `PSPaths`

#### `Name`

`<String>` Artifact name.

- **Parameter Set:**
  - LiteralPath
  - Path
- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌

#### `Path`

`<String[]>` Absolute and/or relative path to the file that need to export as artifact.

- **Parameter Set:** Path
- **Position:** 1
- **Accept Pipeline Input:** True ✔
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** True ✔
- **Alias:**
  - `File`
  - `Files`
  - `Paths`

#### `RetentionTime`

**\[Optional\]** `<Byte>` Duration of artifact expire by days, in range 1\~90.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Alias:**
  - `RetentionDay`

### Output

`<PSCustomObject>` Exported artifact's metadata.

- **`Name`:** Artifact name.
- **`Item` / `Items`:** Artifact items.
- **`Size` / `Sizes`:** Artifact sizes.
- **`FailedItem` / `FailedItems`:** Artifact failed items.
