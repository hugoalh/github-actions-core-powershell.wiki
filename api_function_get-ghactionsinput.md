## `Get-GHActionsInput`

| **Type** | **In Version** |
|:--|:--|
| Function | >= v0.2.0 |

### Description

```ps1
Get-GHActionsInput [-Name] <String[]> [-Require] [-Trim] [<CommonParameters>]
```

Get input.

### Parameter

#### `Name`

`<string[]>` Name of the input.

> - **Parameter Set:** \*
> - **Position:** 0
> - **Value From Pipeline:** Standard ✔
> - **Support Wildcard Characters:** False ❌

#### `Require`

**\[Optional\]** `<switch>` Whether the input is require. If required and not present, will throw an error.

#### `Trim`

**\[Optional\]** `<switch>` Trim the input's value.

### Output

- `<hashtable>` When parameter `Name` has more than 1 elements.
- `<null>` When parameter `Name` has only 1 element, not defined, and not require.
- `<string>` When parameter `Name` has only 1 element.
