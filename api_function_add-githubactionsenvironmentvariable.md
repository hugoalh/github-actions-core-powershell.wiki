## `Add-GitHubActionsEnvironmentVariable`

> **❌ Removed:** This is officially removed, will throw error in the latest version.

- **Type:** Function
- **In Version:** v0.3.X \~ v0.4.X
- **Alias:**
  - `Add-GHActionsEnv`
  - `Add-GHActionsEnvironment`
  - `Add-GHActionsEnvironmentVariable`
  - `Add-GitHubActionsEnv`
  - `Add-GitHubActionsEnvironment`
- **Replaced By:** [`Set-GitHubActionsEnvironmentVariable`](./api_function_set-githubactionsenvironmentvariable#Set-GitHubActionsEnvironmentVariable)

### Description

```ps1
# Parameter Set: multiple (Default)
Add-GitHubActionsEnvironmentVariable [-InputObject] <Hashtable>

# Parameter Set: single
Add-GitHubActionsEnvironmentVariable [-Name] <String> [-Value] <String>
```

Add environment variable to the system environment variables and automatically makes it available to all subsequent actions in the current job; The currently running action cannot access the updated environment variables.

### Parameter

#### `InputObject`

`<Hashtable>` Environment variables.

- **Parameter Set:** multiple
- **Position:** 0
- **Accept Pipeline Input:** True ✔
- **Accept Pipeline Input By Property Name:** False ❌
- **Alias:**
  - `Input`
  - `Object`

#### `Name`

`<String>` Environment variable name.

- **Parameter Set:** single
- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Key`

#### `Value`

`<String>` Environment variable value.

- **Parameter Set:** single
- **Position:** 1
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌

### Output

`<Void>`
