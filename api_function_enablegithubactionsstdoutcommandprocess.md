# `Enable-GitHubActionsStdOutCommandProcess`

- **Type:** Function
- **In Version:** >= v1.6.0
- **Alias:**
  - **(>= v0.3.0)** `Enable-GitHubActionsCommandProcess`
  - **(>= v1.6.0)** `Resume-GitHubActionsCommandProcess`
  - **(>= v1.6.0)** `Resume-GitHubActionsStdOutCommandProcess`
  - **(>= v0.3.0)** `Start-GitHubActionsCommandProcess`
  - **(>= v1.6.0)** `Start-GitHubActionsStdOutCommandProcess`
  - **(v0.3.0 \~ v1.5.X)** `Enable-GitHubActionsCommandProcessing` 👎
  - **(v0.3.0 \~ v1.5.X)** `Enable-GitHubActionsCommandsProcess` 👎
  - **(v0.3.0 \~ v1.5.X)** `Enable-GitHubActionsCommandsProcessing` 👎
  - **(v0.3.0 \~ v1.5.X)** `Enable-GitHubActionsProcessCommand` 👎
  - **(v0.3.0 \~ v1.5.X)** `Enable-GitHubActionsProcessCommands` 👎
  - **(v0.3.0 \~ v1.5.X)** `Enable-GitHubActionsProcessingCommand` 👎
  - **(v0.3.0 \~ v1.5.X)** `Enable-GitHubActionsProcessingCommands` 👎
  - **(v0.3.0 \~ v1.5.X)** `Start-GitHubActionsCommandProcessing` 👎
  - **(v0.3.0 \~ v1.5.X)** `Start-GitHubActionsCommandsProcess` 👎
  - **(v0.3.0 \~ v1.5.X)** `Start-GitHubActionsCommandsProcessing` 👎
  - **(v0.3.0 \~ v1.5.X)** `Start-GitHubActionsProcessCommand` 👎
  - **(v0.3.0 \~ v1.5.X)** `Start-GitHubActionsProcessCommands` 👎
  - **(v0.3.0 \~ v1.5.X)** `Start-GitHubActionsProcessingCommand` 👎
  - **(v0.3.0 \~ v1.5.X)** `Start-GitHubActionsProcessingCommands` 👎

## Description

```ps1
Enable-GitHubActionsStdOutCommandProcess
  [-EndToken] <String>
```

Enable process all of the stdout commands, to allow execute any stdout command.

## Parameter

### `EndToken`

`<String>` An end token from disable stdout command process.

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

## Output

`<Void>`
