# `Set-GitHubActionsEnvironmentVariable`

> **👀 Looking For Something Else**
>
> [Looking for legacy `Set-GitHubActionsEnvironmentVariable`? That is moved to here!](./legacy_api_function_setgithubactionsenvironmentvariable)

- **Type:** Function
- **In Version:** >= v2.0.0
- **Alias:**
  - `Set-GitHubActionsEnv`

Set environment variable for the current step and/or all of the subsequent steps in the current job.

- ```ps1
  Set-GitHubActionsEnvironmentVariable
    [-Name] <String>
    [-Value] <String>
    [-NoToUpper]
    [-Scope <EnumFlag:GitHubActionsEnvironmentVariableScopes>]
    [-Optimize]
  ```

## Parameter

### `Name`

`<String>` Name of the environment variable.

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

**\[Optional\]** Whether to have an optimize operation by replace exist command instead of add command directly.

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

- **Position:** 1
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔️
- **Accept Wildcard Characters:** False ❌

## Output

`<Void>`
