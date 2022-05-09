## `Disable-GitHubActionsProcessingCommand`

- **Type:** Function
- **In Version:** >= v0.3.0
- **Alias:**
  - `Disable-GHActionsCommandProcessing`
  - `Disable-GHActionsProcessingCommand`
  - `Disable-GitHubActionsCommandProcessing`

### Description

```ps1
Disable-GitHubActionsProcessingCommand [[-EndToken] <String>]
```

Stop processing any workflow commands to allow log anything without accidentally running workflow commands.

### Parameter

#### `EndToken`

**\[Optional\]** `<String = ((New-Guid).Guid -replace '-', '')>` An end token for function [`Enable-GitHubActionsProcessingCommand`](./api_function_enable-githubactionsprocessingcommand#Enable-GitHubActionsProcessingCommand), this should be as unique as possible, must not match GitHub Actions commands, and must be at least 4 characters.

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

`<String>` An end token for function [`Enable-GitHubActionsProcessingCommand`](./api_function_enable-githubactionsprocessingcommand#Enable-GitHubActionsProcessingCommand).
