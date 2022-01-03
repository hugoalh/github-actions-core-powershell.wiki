## `Add-GHActionsPATH`

| **Type** | **In Version** |
|:--|:--|
| Function | >= v0.2.0 |

### Description

```ps1
Add-GHActionsPATH [-Path] <String[]> [<CommonParameters>]
```

Add directory to the system `PATH` variable and automatically makes it available to all subsequent actions in the current job; The currently running action cannot access the updated path variable.

### Parameter

#### `Path`

`<string[]>` System path.

> - **Parameter Set:** \*
> - **Position:** 0
> - **Value From Pipeline:** True (Standard & Property Name) ✔
> - **Support Wildcard Characters:** False ❌

### Output

`<void>`
