## `Add-GHActionsSecretMask`

| **Type** | **In Version** |
|:--|:--|
| Function | >= v0.2.0 |

### Description

```ps1
Add-GHActionsSecretMask [-Value] <String> [-Smart] [<CommonParameters>]
```

Make a secret will get masked from the log.

### Parameter

#### `Value`

`<string>` The secret.

> - **Parameter Set:** \*
> - **Position:** 0
> - **Value From Pipeline:** Standard ✔
> - **Support Wildcard Characters:** False ❌

#### `Smart`

**\[Optional\]** `<switch>` Use improved method to well make a secret will get masked from the log.

### Output

`<void>`
