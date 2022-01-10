## `Enable-GHActionsProcessingCommand`

| **Type** | **In Version** |
|:--|:--|
| Function | >= v0.2.0 |

### Description

```ps1
Enable-GHActionsProcessingCommand [-EndToken] <String> [<CommonParameters>]
```

Resume processing any workflow commands to allow running workflow commands.

### Parameter

#### `EndToken`

`<string>` An end token from function [`Disable-GHActionsProcessingCommand`](./api_function_disable-ghactionsprocessingcommand#Disable-GHActionsProcessingCommand).

> - **Parameter Set:** \*
> - **Position:** 0
> - **Value From Pipeline:** False ❌
> - **Support Wildcard Characters:** False ❌

### Output

`<void>`
