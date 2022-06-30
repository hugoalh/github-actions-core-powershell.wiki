## `Import-GitHubActionsArtifact`

> **🧪 Experimental:** This is in testing, maybe available in the latest version and/or future version.

> **🔘 NodeJS Wrapper:** This dependents and requires NodeJS to execute.

- **Type:** Function
- **In Version:** >= v0.5.0
- **Alias:**
  - `Restore-GitHubActionsArtifact`

### Description

```ps1
# Parameter Set: All
Import-GitHubActionsArtifact -All [-Destination <String>]

# Parameter Set: Select (Default)
Import-GitHubActionsArtifact [-Name] <String[]> [-CreateSubfolder] [-Destination <String>]
```

Import artifact that shared data from previous job in the same workflow.

### Parameter

#### `All`

`<Switch>` Import all artifacts that shared data from previous job in the same workflow; Always create subfolder.

- **Parameter Set:** All
- **Position:** Named

#### `CreateSubfolder`

**\[Optional\]** `<Switch>` Create a subfolder with artifact name and put data into here; When parameter `Name` has multiple values, this parameter will ignore.

- **Parameter Set:** Select
- **Position:** Named

#### `Destination`

**\[Optional\]** `<String>` Artifact destination.

- **Parameter Set:**
  - All
  - Select
- **Default Value:**
  ```ps1
  $Env:GITHUB_WORKSPACE
  ```
- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Dest`
  - `Target`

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
- **Accept Pipeline Input By Property Name:** False ❌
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
- **Alias:**
  - `RetentionDay`

### Output

`<PSCustomObject>` Exported artifact's metadata.

- **`Name`:** Artifact name.
- **`Item` / `Items`:** Artifact items.
- **`Size` / `Sizes`:** Artifact sizes.
- **`FailedItem` / `FailedItems`:** Artifact failed items.
