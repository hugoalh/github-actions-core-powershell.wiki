## `Add-GitHubActionsPATH`

- **Type:** Function
- **In Version:** >= v0.3.0

### Description

```ps1
Add-GitHubActionsPATH [-Path] <String[]> [-NoValidator] [-Scope <EnumFlag:GitHubActionsEnvironmentVariableScopes>]
```

Add PATH to current step and all subsequent steps in the current job.

### Parameter

#### `NoValidator`

**\[Optional\]** `<Switch>` Do not check the PATH whether is valid.

- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌
- **Alias:**
  - `NoValidate`
  - `SkipValidate`
  - `SkipValidator`

#### `Path`

`<String[]>` Path.

- **Position:** 0
- **Accept Pipeline Input:** True ✔
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Paths`

#### `Scope`

**\[Optional\]** [`<EnumFlag:GitHubActionsEnvironmentVariableScopes>`](./api_enumflag_githubactionsenvironmentvariablescopes#GitHubActionsEnvironmentVariableScopes) Scope of PATH.

- **Default Value:**
  ```ps1
  [GitHubActionsEnvironmentVariableScopes]3
  ```
- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌

### Output

`<Void>`
