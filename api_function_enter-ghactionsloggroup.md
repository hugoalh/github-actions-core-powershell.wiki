## `Enter-GHActionsLogGroup`

| **Type** | **In Version** |
|:--|:--|
| Function | >= v0.2.0 |

### Description

```ps1
Enter-GHActionsLogGroup [-Title] <String> [<CommonParameters>]
```

Create an expandable group in the log; Anything write to the log between `Enter-GHActionsLogGroup` and `Exit-GHActionsLogGroup` commands are inside an expandable group in the log.

### Parameter

#### `Title`

`<string>` Title of the log group.

> - **Parameter Set:** \*
> - **Position:** 0
> - **Value From Pipeline:** False ❌
> - **Support Wildcard Characters:** False ❌

### Output

`<void>`
