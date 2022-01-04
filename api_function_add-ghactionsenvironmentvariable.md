## `Add-GHActionsEnvironmentVariable`

| **Type** | **In Version** |
|:--|:--|
| Function | >= v0.2.0 |

### Description

```ps1
# Single
Add-GHActionsEnvironmentVariable [-Name] <String> [-Value] <String> [<CommonParameters>]

# Multiple
Add-GHActionsEnvironmentVariable [-InputObject] <Object> [<CommonParameters>]
```

Add environment variable to the system environment variables and automatically makes it available to all subsequent actions in the current job; The currently running action cannot access the updated environment variables.

### Parameter

#### `Name`

`<string>` Environment variable name.

> - **Parameter Set:** Single
> - **Position:** 0
> - **Value From Pipeline:** False ❌
> - **Support Wildcard Characters:** False ❌

#### `Value`

`<string>` Environment variable value.

> - **Parameter Set:** Single
> - **Position:** 1
> - **Value From Pipeline:** False ❌
> - **Support Wildcard Characters:** False ❌

#### `InputObject`

`<(hashtable | psobject | pscustomobject | string)>` Environment variables.

> - **Parameter Set:** Multiple
> - **Position:** 0
> - **Value From Pipeline:** Standard ✔
> - **Support Wildcard Characters:** False ❌

### Output

`<void>`
