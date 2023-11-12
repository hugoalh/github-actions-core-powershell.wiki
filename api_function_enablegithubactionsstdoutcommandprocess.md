# `Enable-GitHubActionsStdOutCommandProcess`

- **Type:** Function
- **In Version:** >= v1.6.0
- **Alias:**
  - `Enable-GitHubActionsCommandProcess`
  - `Resume-GitHubActionsCommandProcess`
  - `Resume-GitHubActionsStdOutCommandProcess`
  - `Start-GitHubActionsCommandProcess`
  - `Start-GitHubActionsStdOutCommandProcess`

Enable process all of the stdout commands, to allow execute any stdout command.

- ```ps1
  Enable-GitHubActionsStdOutCommandProcess
    [-EndToken] <String>
  ```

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
