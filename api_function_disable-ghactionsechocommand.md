## `Disable-GHActionsEchoCommand`

| **Type** | **In Version** |
|:--|:--|
| Function | >= v0.2.0 |

### Description

```ps1
Disable-GHActionsEchoCommand [<CommonParameters>]
```

Disable echoing of workflow commands, the workflow run's log will not show the command itself; A workflow command is echoed if there are any errors processing the command; Secret `ACTIONS_STEP_DEBUG` will ignore this.

### Parameter

*N/A*

### Output

`<void>`
