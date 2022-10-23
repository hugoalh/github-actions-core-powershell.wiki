## `Set-GitHubActionsEnvironmentVariable`

- **Type:** Function
- **In Version:** >= v0.5.0
- **Alias:**
  - `Set-GitHubActionsEnv`
  - `Set-GitHubActionsEnvironment`

### Description

```ps1
# Parameter Set: Multiple (Default)
Set-GitHubActionsEnvironmentVariable [-InputObject] <Hashtable> [-NoToUpper] [-Scope <EnumFlag:GitHubActionsEnvironmentVariableScopes>]

# Parameter Set: Single
Set-GitHubActionsEnvironmentVariable [-Name] <String> [-Value] <String> [-NoToUpper] [-Scope <EnumFlag:GitHubActionsEnvironmentVariableScopes>]
```

Set environment variable to the current step and/or all of the subsequent steps in the current job.

### Parameter

#### `InputObject`

`<Hashtable>` Environment variables.

- **Parameter Set:** Multiple
- **Position:** 0
- **Accept Pipeline Input:** True ✔
- **Accept Pipeline Input By Property Name:** False ❌
- **Alias:**
  - `Input`
  - `Object`

#### `Name`

`<String>` Name of the environment variable.

- **Parameter Set:** Single
- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Key`

#### `NoToUpper`

**\[Optional\]** `<Switch>` Whether to not format names of the environment variable to the upper case.

- **Position:** Named
- **Accept Pipeline Input By Property Name:**
  - **(>= v1.1.0)** True ✔
  - **(< v1.1.0)** False ❌
- **Alias:**
  - `NoToUpperCase`

#### `Scope`

**\[Optional\]** [`<EnumFlag:GitHubActionsEnvironmentVariableScopes>`](./api_enumflag_githubactionsenvironmentvariablescopes#GitHubActionsEnvironmentVariableScopes) Scope of the environment variable(s).

- **Default Value:**
  ```ps1
  [GitHubActionsEnvironmentVariableScopes]3
  ```
- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:**
  - **(>= v1.1.0)** True ✔
  - **(< v1.1.0)** False ❌
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - **(>= v1.1.0)** `Scopes`

#### `Value`

`<String>` Value of the environment variable.

- **Parameter Set:** Single
- **Position:** 1
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌

### Output

`<Void>`
