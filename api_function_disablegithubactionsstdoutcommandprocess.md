# `Disable-GitHubActionsStdOutCommandProcess`

- **Type:** Function
- **In Version:** >= v1.6.0
- **Alias:**
  - **(>= v0.3.0)** `Disable-GitHubActionsCommandProcess`
  - **(>= v0.3.0)** `Stop-GitHubActionsCommandProcess`
  - **(>= v1.6.0)** `Stop-GitHubActionsStdOutCommandProcess`
  - **(>= v1.6.0)** `Suspend-GitHubActionsCommandProcess`
  - **(>= v1.6.0)** `Suspend-GitHubActionsStdOutCommandProcess`
  - **(v0.3.0 \~ v1.5.X)** `Disable-GitHubActionsCommandProcessing` 👎
  - **(v0.3.0 \~ v1.5.X)** `Disable-GitHubActionsCommandsProcess` 👎
  - **(v0.3.0 \~ v1.5.X)** `Disable-GitHubActionsCommandsProcessing` 👎
  - **(v0.3.0 \~ v1.5.X)** `Disable-GitHubActionsProcessCommand` 👎
  - **(v0.3.0 \~ v1.5.X)** `Disable-GitHubActionsProcessCommands` 👎
  - **(v0.3.0 \~ v1.5.X)** `Disable-GitHubActionsProcessingCommand` 👎
  - **(v0.3.0 \~ v1.5.X)** `Disable-GitHubActionsProcessingCommands` 👎
  - **(v0.3.0 \~ v1.5.X)** `Stop-GitHubActionsCommandProcessing` 👎
  - **(v0.3.0 \~ v1.5.X)** `Stop-GitHubActionsCommandsProcess` 👎
  - **(v0.3.0 \~ v1.5.X)** `Stop-GitHubActionsCommandsProcessing` 👎
  - **(v0.3.0 \~ v1.5.X)** `Stop-GitHubActionsProcessCommand` 👎
  - **(v0.3.0 \~ v1.5.X)** `Stop-GitHubActionsProcessCommands` 👎
  - **(v0.3.0 \~ v1.5.X)** `Stop-GitHubActionsProcessingCommand` 👎
  - **(v0.3.0 \~ v1.5.X)** `Stop-GitHubActionsProcessingCommands` 👎

## Description

```ps1
Disable-GitHubActionsStdOutCommandProcess
  [[-EndToken] <String>]
```

Disable process all of the stdout commands, to allow log anything without accidentally execute any stdout command.

## Parameter

### `EndToken`

**\[Optional\]** `<String>` An end token for re-enable stdout command process, must be in single line string, more than or equal to 4 characters, and not match any GitHub Actions commands.

- **Default Value:** *A random token.*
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

`<String>` An end token for re-enable stdout command process.
