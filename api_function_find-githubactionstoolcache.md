## `Find-GitHubActionsToolCache`

> **🔘 NodeJS Wrapper:** This dependents and requires NodeJS to invoke.

- **Type:** Function
- **In Version:** >= v0.5.0

### Description

```ps1
Find-GitHubActionsToolCache [-Name] <String> [-Version <String>] [-Architecture <String>]
```

Find the path of a tool in the local installed tool cache.

### Parameter

#### `Architecture`

**\[Optional\]** `<String>` Architecture of the tool; Default to the architecture of the current machine.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Arch`

#### `Name`

`<String>` Name of the tool.

- **Position:** 0
- **Accept Pipeline Input:** True ✔
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `ToolName`

#### `Version`

**\[Optional\]** `<String>` Version of the tool, by Semantic Versioning (SemVer); Default to all of the versions.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - **(>= v1.1.0)** `V`
  - `Ver`

### Output

- `<String>` Absolute path of a version of a tool.
- `<String[]>` Absolute paths of all of the versions of a tool.
