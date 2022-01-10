## `Disable-GHActionsProcessingCommand`

| **Type** | **In Version** |
|:--|:--|
| Function | >= v0.2.0 |

### Description

```ps1
Disable-GHActionsProcessingCommand [[-EndToken] <String>] [<CommonParameters>]
```

Stop processing any workflow commands to allow log anything without accidentally running workflow commands.

### Parameter

#### `EndToken`

**\[Optional\]** `<string = (New-Guid).Guid>` An end token (default to GUID) to use in function [`Enable-GHActionsProcessingCommand`](./api_function_enable-ghactionsprocessingcommand#Enable-GHActionsProcessingCommand).

> - **Parameter Set:** \*
> - **Position:** 0
> - **Value From Pipeline:** False ❌
> - **Support Wildcard Characters:** False ❌


### Output

`<string>` An end token (default to GUID) to use in function [`Enable-GHActionsProcessingCommand`](./api_function_enable-ghactionsprocessingcommand#Enable-GHActionsProcessingCommand).
