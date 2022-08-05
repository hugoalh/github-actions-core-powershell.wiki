## `Disable-GitHubActionsProcessingCommands`

- **Type:** Function
- **In Version:** >= v0.3.0
- **Alias:**
  - **(v0.3.X \~ v0.4.X)** `Disable-GHActionsCommandProcess`
  - **(v0.3.X \~ v0.4.X)** `Disable-GHActionsCommandProcessing`
  - **(v0.3.X \~ v0.4.X)** `Disable-GHActionsCommandsProcess`
  - **(v0.3.X \~ v0.4.X)** `Disable-GHActionsCommandsProcessing`
  - **(v0.3.X \~ v0.4.X)** `Disable-GHActionsProcessCommand`
  - **(v0.3.X \~ v0.4.X)** `Disable-GHActionsProcessCommands`
  - **(v0.3.X \~ v0.4.X)** `Disable-GHActionsProcessingCommand`
  - **(v0.3.X \~ v0.4.X)** `Disable-GHActionsProcessingCommands`
  - `Disable-GitHubActionsCommandProcess`
  - `Disable-GitHubActionsCommandProcessing`
  - `Disable-GitHubActionsCommandsProcess`
  - `Disable-GitHubActionsCommandsProcessing`
  - `Disable-GitHubActionsProcessCommand`
  - `Disable-GitHubActionsProcessCommands`
  - `Disable-GitHubActionsProcessingCommand`
  - **(v0.3.X \~ v0.4.X)** `Stop-GHActionsCommandProcess`
  - **(v0.3.X \~ v0.4.X)** `Stop-GHActionsCommandProcessing`
  - **(v0.3.X \~ v0.4.X)** `Stop-GHActionsCommandsProcess`
  - **(v0.3.X \~ v0.4.X)** `Stop-GHActionsCommandsProcessing`
  - **(v0.3.X \~ v0.4.X)** `Stop-GHActionsProcessCommand`
  - **(v0.3.X \~ v0.4.X)** `Stop-GHActionsProcessCommands`
  - **(v0.3.X \~ v0.4.X)** `Stop-GHActionsProcessingCommand`
  - **(v0.3.X \~ v0.4.X)** `Stop-GHActionsProcessingCommands`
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
  '012..xyz'# >= v0.5.4, random 64 characters with pool 0~9 and a~z
  (New-Guid).Guid -replace '-', ''# <= v0.5.3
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
