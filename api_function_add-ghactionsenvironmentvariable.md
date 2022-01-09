## `Add-GHActionsEnvironmentVariable`

| **Type** | **In Version** |
|:--|:--|
| Function | >= v0.2.0 |

### Description

```ps1
# 1
Add-GHActionsEnvironmentVariable [-InputObject] <Object> [<CommonParameters>]

# 2
Add-GHActionsEnvironmentVariable [-Name] <String> [-Value] <String> [<CommonParameters>]
```

Add environment variable to the system environment variables and automatically makes it available to all subsequent actions in the current job; The currently running action cannot access the updated environment variables.

### Parameter

#### `InputObject`

`<(hashtable | string)>` Environment variables.

> - **Parameter Set:** 1
> - **Position:** 0
> - **Value From Pipeline:** Standard ✔
> - **Support Wildcard Characters:** False ❌

#### `Name`

`<string>` Environment variable name.

> - **Parameter Set:** 2
> - **Position:** 0
> - **Value From Pipeline:** False ❌
> - **Support Wildcard Characters:** False ❌

#### `Value`

`<string>` Environment variable value.

> - **Parameter Set:** 2
> - **Position:** 1
> - **Value From Pipeline:** False ❌
> - **Support Wildcard Characters:** False ❌

### Output

`<void>`
