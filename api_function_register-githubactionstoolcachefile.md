## `Register-GitHubActionsToolCacheFile`

> **🧪 Experimental:** This is in testing, maybe available in the latest version and/or future version.

> **🔘 NodeJS Wrapper:** This dependents and requires NodeJS to execute.

- **Type:** Function
- **In Version:** >= v0.5.0

### Description

```ps1
Register-GitHubActionsToolCacheFile [-Source] <String> [-Target] <String> [-Name] <String> [-Version] <String> [-Architecture <String>]
```

Register a tool file to cache and install in the tool cache.

### Parameter

#### `Architecture`

**\[Optional\]** `<String>` Tool architecture; Default to current machine architecture.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Arch`

#### `Name`

`<String>` Tool name.

- **Position:** 2
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `ToolName`

#### `Source`

`<String>` Tool file.

- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `SourceFile`

#### `Target`

`<String>` Tool file in the tool cache.

- **Position:** 1
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `TargetFile`

#### `Version`

`<String>` Tool version, by Semantic Versioning (SemVer)

- **Position:** 3
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Ver`

### Output

`<String>` Tool cached path.
