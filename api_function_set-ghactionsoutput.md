## `Set-GHActionsOutput`

| **Type** | **In Version** |
|:--|:--|
| Function | >= v0.2.0 |

### Description

```ps1
# 1
Set-GHActionsOutput [-InputObject] <Hashtable> [<CommonParameters>]

# 2
Set-GHActionsOutput [-Name] <String> [-Value] <String> [<CommonParameters>]
```

Set output.

### Parameter

#### `InputObject`

`<hashtable>` Output.

> - **Parameter Set:** 1
> - **Position:** 0
> - **Value From Pipeline:** Standard ✔
> - **Support Wildcard Characters:** False ❌

#### `Name`

`<string>` Name of the output.

> - **Parameter Set:** 2
> - **Position:** 0
> - **Value From Pipeline:** False ❌
> - **Support Wildcard Characters:** False ❌

#### `Value`

`<string>` Value of the output.

> - **Parameter Set:** 2
> - **Position:** 1
> - **Value From Pipeline:** False ❌
> - **Support Wildcard Characters:** False ❌

### Output

`<void>`
