# `Set-GitHubActionsEnvironmentVariable`

- **Type:** Function
- **In Version:** >= v0.5.0
- **Alias:**
  - `Set-GitHubActionsEnv`
  - **(< v2.0.0)** `Set-GitHubActionsEnvironment`

Set environment variable for the current step and/or all of the subsequent steps in the current job.

- ```ps1
  # >= v2.0.0
  Set-GitHubActionsEnvironmentVariable
    [-Name] <String>
    [-Value] <String>
    [-NoToUpper]
    [-Scope <EnumFlag:GitHubActionsEnvironmentVariableScopes>]
    [-Optimize]
  ```
- ```ps1
  # < v2.0.0; Parameter Set: Single (Default)
  Set-GitHubActionsEnvironmentVariable
    [-Name] <String>
    [-Value] <String>
    [-NoToUpper]
    [-Scope <EnumFlag:GitHubActionsEnvironmentVariableScopes>]
  ```
- ```ps1
  # < v2.0.0; Parameter Set: Multiple
  Set-GitHubActionsEnvironmentVariable
    [-InputObject] <Hashtable>
    [-NoToUpper]
    [-Scope <EnumFlag:GitHubActionsEnvironmentVariableScopes>]
  ```

## Parameter

### `Name`

`<String>` Name of the environment variable.

- **Parameter Set: (< v2.0.0)** Single
- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔️
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Key`

### `NoToUpper`

**\[Optional\]** `<Switch>` Whether to not format names of the environment variable to the upper case.

- **Position:** Named
- **Accept Pipeline Input By Property Name:** True ✔️
- **Alias:**
  - `NoToUpperCase`

### `Optimize`

**(>= v2.0.0) \[Optional\]** Whether to have an optimize operation by replace exist command instead of add command directly.

- **Position:** Named
- **Accept Pipeline Input By Property Name:** True ✔️

### `Scope`

**\[Optional\]** [`<EnumFlag:GitHubActionsEnvironmentVariableScopes>`](./api_enumflag_githubactionsenvironmentvariablescopes) Scope of the environment variable(s).

- **Default Value:**
  ```ps1
  [GitHubActionsEnvironmentVariableScopes]3
  ```
- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔️
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Scopes`

### `Value`

`<String>` Value of the environment variable.

- **Parameter Set: (< v2.0.0)** Single
- **Position:** 1
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔️
- **Accept Wildcard Characters:** False ❌

### `InputObject`

> **👎 Deprecated:** This is officially deprecated, maybe throw warning in the latest version, and maybe remove in the future version.

`<Hashtable>` Environment variables.

- **Parameter Set: (< v2.0.0)** Multiple
- **Position:** 0
- **Accept Pipeline Input:** True ✔️
- **Accept Pipeline Input By Property Name:** False ❌
- **Alias:**
  - `Input`
  - `Object`

## Output

`<Void>`
