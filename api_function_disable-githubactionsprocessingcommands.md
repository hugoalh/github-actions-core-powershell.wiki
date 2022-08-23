## `Disable-GitHubActionsProcessingCommands`

- **Type:** Function
- **In Version:** >= v0.3.0
- **Alias:**
  - `Disable-GitHubActionsCommandProcess`
  - `Disable-GitHubActionsCommandProcessing`
  - `Disable-GitHubActionsCommandsProcess`
  - `Disable-GitHubActionsCommandsProcessing`
  - `Disable-GitHubActionsProcessCommand`
  - `Disable-GitHubActionsProcessCommands`
  - `Disable-GitHubActionsProcessingCommand`
  - `Stop-GitHubActionsCommandProcess`
  - `Stop-GitHubActionsCommandProcessing`
  - `Stop-GitHubActionsCommandsProcess`
  - `Stop-GitHubActionsCommandsProcessing`
  - `Stop-GitHubActionsProcessCommand`
  - `Stop-GitHubActionsProcessCommands`
  - `Stop-GitHubActionsProcessingCommand`
  - `Stop-GitHubActionsProcessingCommands`

### Description

```ps1
Disable-GitHubActionsProcessingCommands [[-EndToken] <String>]
```

Disable processing any commands, to allow log anything without accidentally execute any commands.

### Parameter

#### `EndToken`

**\[Optional\]** `<String>` An end token for function [`Enable-GitHubActionsProcessingCommands`](./api_function_enable-githubactionsprocessingcommands#Enable-GitHubActionsProcessingCommands), must be in single line string, more than or equal to 4 characters, not match any GitHub Actions commands, and unique.

- **Default Value:**
  ```ps1
  '012..xyz'# Random 64 characters with pool 0~9 and a~z
  ```
- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `EndKey`
  - `EndValue`
  - `Key`
  - `Token`
  - `Value`

### Output

`<String>` An end token for function [`Enable-GitHubActionsProcessingCommands`](./api_function_enable-githubactionsprocessingcommands#Enable-GitHubActionsProcessingCommands).
