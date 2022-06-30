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

#### `Name`

`<String[]>` Artifact name.

- **Parameter Set:** Select
- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌

### Output

`<PSCustomObject[]>` Imported artifacts' metadata.

- **`Name`:** Artifact name.
- **`Path`:** Artifact destination path.
