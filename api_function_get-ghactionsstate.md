## `Get-GHActionsState`

| **Type** | **In Version** |
|:--|:--|
| Function | >= v0.2.0 |

### Description

```ps1
Get-GHActionsState [-Name] <String[]> [-Require] [-Trim] [<CommonParameters>]
```

Get state.

### Parameter

#### `Name`

`<string[]>` Name of the state.

> - **Parameter Set:** \*
> - **Position:** 0
> - **Value From Pipeline:** Standard ✔
> - **Support Wildcard Characters:** False ❌

#### `Trim`

**\[Optional\]** `<switch>` Trim the state's value.

### Output

- `<hashtable>` When parameter `Name` has more than 1 elements.
- `<null>` When parameter `Name` has only 1 element and not defined.
- `<string>` When parameter `Name` has only 1 element.
