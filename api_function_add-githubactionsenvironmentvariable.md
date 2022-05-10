## `Add-GitHubActionsEnvironmentVariable`

- **Type:** Function
- **In Version:** >= v0.3.0
- **Alias:**
  - `Add-GHActionsEnv`
  - `Add-GHActionsEnvironment`
  - `Add-GHActionsEnvironmentVariable`
  - `Add-GitHubActionsEnv`
  - `Add-GitHubActionsEnvironment`

### Description

```ps1
# Parameter Set: Multiple (Default)
Add-GitHubActionsEnvironmentVariable [-InputObject] <Hashtable>

# Parameter Set: Single
Add-GitHubActionsEnvironmentVariable [-Name] <String> [-Value] <String>
```

Add environment variable to the system environment variables and automatically makes it available to all subsequent actions in the current job; The currently running action cannot access the updated environment variables.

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

#### `Value`

`<String>` Environment variable value.

- **Parameter Set:** Single
- **Position:** 1
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌

### Output

`<Void>`
