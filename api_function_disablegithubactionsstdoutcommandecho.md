# `Disable-GitHubActionsStdOutCommandEcho`

- **Type:** Function
- **In Version:** >= v1.6.0
- **Alias:**
  - `Disable-GitHubActionsCommandEcho`
  - `Stop-GitHubActionsCommandEcho`
  - `Stop-GitHubActionsStdOutCommandEcho`

Disable echo most of the stdout commands, the log will not show the stdout command itself unless there has any issues; Environment variable `ACTIONS_STEP_DEBUG` will ignore this setting.

- ```ps1
  Disable-GitHubActionsStdOutCommandEcho
  ```

## Parameter

*N/A*

## Output

`<Void>`
