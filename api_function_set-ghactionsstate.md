## `Set-GHActionsState`

| **Type** | **In Version** |
|:--|:--|
| Function | >= v0.2.0 |

### Description

```ps1
# 1
Set-GHActionsState [-InputObject] <Hashtable> [<CommonParameters>]

# 2
Set-GHActionsState [-Name] <String> [-Value] <String> [<CommonParameters>]
```

Set state.

### Parameter

#### `InputObject`

`<hashtable>` State.

> - **Parameter Set:** 1
> - **Position:** 0
> - **Value From Pipeline:** Standard ✔
> - **Support Wildcard Characters:** False ❌

#### `Name`

`<string>` Name of the state.

> - **Parameter Set:** 2
> - **Position:** 0
> - **Value From Pipeline:** False ❌
> - **Support Wildcard Characters:** False ❌

#### `Value`

`<string>` Value of the state.

> - **Parameter Set:** 2
> - **Position:** 1
> - **Value From Pipeline:** False ❌
> - **Support Wildcard Characters:** False ❌

### Output

`<void>`
