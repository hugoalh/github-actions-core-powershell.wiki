## `Disable-GitHubActionsEchoCommand`

- **Type:** Function
- **In Version:** >= v0.3.0
- **Alias:**
  - `Disable-GHActionsCommandEcho`
  - `Disable-GHActionsEchoCommand`
  - `Disable-GitHubActionsCommandEcho`

### Description

```ps1
Disable-GitHubActionsEchoCommand
```

Disable echoing of workflow commands, the workflow run's log will not show the command itself; A workflow command is echoed if there are any errors processing the command; Secret `ACTIONS_STEP_DEBUG` will ignore this.

### Parameter

*N/A*

### Output

`<Void>`
