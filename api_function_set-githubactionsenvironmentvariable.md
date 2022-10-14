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

Set environment variable to current step and all of the subsequent steps in the current job.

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

`<String>` Environment variable name.

- **Parameter Set:** Single
- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Key`

#### `NoToUpper`

**\[Optional\]** `<Switch>` Do not format environment variable name to upper case.

- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌
- **Alias:**
  - `NoToUpperCase`

#### `Scope`

**\[Optional\]** [`<EnumFlag:GitHubActionsEnvironmentVariableScopes>`](./api_enumflag_githubactionsenvironmentvariablescopes#GitHubActionsEnvironmentVariableScopes) Scope of environment variable.

- **Default Value:**
  ```ps1
  [GitHubActionsEnvironmentVariableScopes]3
  ```
- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌

#### `Value`

`<String>` Environment variable value.

- **Parameter Set:** Single
- **Position:** 1
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌

### Output

`<Void>`
