# `Register-GitHubActionsToolCacheDirectory`

> **🔘 NodeJS Wrapper**
>
> This dependents and requires NodeJS to invoke.

- **Type:** Function
- **In Version:** >= v0.5.0

Register a tool directory to cache and install in the tool cache.

- ```ps1
  Register-GitHubActionsToolCacheDirectory
    [-Source] <String>
    [-Name] <String>
    [-Version] <SemVer>
    [-Architecture <String>]
  ```

## Parameter

### `Architecture`

**\[Optional\]** `<String>` Architecture for the tool; Default to the architecture of the current machine.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔️
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Arch`

### `Name`

`<String>` Name for the tool.

- **Position:** 1
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔️
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `ToolName`

### `Source`

`<String>` Path of the tool directory.

- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔️
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `SourceDirectory`

### `Version`

`<SemVer>` Version for the tool, by [Semantic Versioning (SemVer) 2.0.0](https://semver.org/spec/v2.0.0.html).

- **Position:** 2
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔️
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - **(< v2.0.0)** `V`
  - **(< v2.0.0)** `Ver`

## Output

`<String>` Absolute path of the tool cached.
