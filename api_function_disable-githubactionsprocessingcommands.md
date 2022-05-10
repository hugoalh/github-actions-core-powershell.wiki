## `Disable-GitHubActionsProcessingCommands`

- **Type:** Function
- **In Version:** >= v0.3.0
- **Alias:**
  - `Disable-GHActionsCommandProcess`
  - `Disable-GHActionsCommandProcessing`
  - `Disable-GHActionsCommandsProcess`
  - `Disable-GHActionsCommandsProcessing`
  - `Disable-GHActionsProcessCommand`
  - `Disable-GHActionsProcessCommands`
  - `Disable-GHActionsProcessingCommand`
  - `Disable-GHActionsProcessingCommands`
  - `Disable-GitHubActionsCommandProcess`
  - `Disable-GitHubActionsCommandProcessing`
  - `Disable-GitHubActionsCommandsProcess`
  - `Disable-GitHubActionsCommandsProcessing`
  - `Disable-GitHubActionsProcessCommand`
  - `Disable-GitHubActionsProcessCommands`
  - `Disable-GitHubActionsProcessingCommand`
  - `Stop-GHActionsCommandProcess`
  - `Stop-GHActionsCommandProcessing`
  - `Stop-GHActionsCommandsProcess`
  - `Stop-GHActionsCommandsProcessing`
  - `Stop-GHActionsProcessCommand`
  - `Stop-GHActionsProcessCommands`
  - `Stop-GHActionsProcessingCommand`
  - `Stop-GHActionsProcessingCommands`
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

Stop processing any commands to allow log anything without accidentally running commands.

### Parameter

#### `EndToken`

**\[Optional\]** `<String = ((New-Guid).Guid -replace '-', '')>` An end token for function [`Enable-GitHubActionsProcessingCommands`](./api_function_enable-githubactionsprocessingcommands#Enable-GitHubActionsProcessingCommands), this should be as unique as possible, must not match commands, and must be at least 4 characters.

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
