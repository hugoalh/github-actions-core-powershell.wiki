## `Disable-GHActionsProcessingCommand`

| **Type** | **In Version** |
|:--|:--|
| Function | >= v0.2.0 |

### Description

```ps1
Disable-GHActionsProcessingCommand [<CommonParameters>]
```

Stop processing any workflow commands to allow log anything without accidentally running workflow commands.

### Parameter

*N/A*

### Output

`<string>` A GUID token to use in function [`Enable-GHActionsProcessingCommand`](./api_function_enable-ghactionsprocessingcommand#Enable-GHActionsProcessingCommand).
