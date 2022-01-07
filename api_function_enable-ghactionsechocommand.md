## `Enable-GHActionsEchoCommand`

| **Type** | **In Version** |
|:--|:--|
| Function | >= v0.2.0 |

### Description

```ps1
Enable-GHActionsEchoCommand [<CommonParameters>]
```

Enable echoing of workflow commands, the workflow run's log will show the command itself; The `add-mask`, `debug`, `warning`, and `error` commands do not support echoing because their outputs are already echoed to the log; Secret `ACTIONS_STEP_DEBUG` will ignore this.

### Parameter

*N/A*

### Output

`<void>`
