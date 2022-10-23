## `Get-GitHubActionsWorkflowRunUri`

- **Type:** Function
- **In Version:** >= v0.5.0
- **Alias:**
  - `Get-GitHubActionsWorkflowRunUrl`

### Description

```ps1
Get-GitHubActionsWorkflowRunUri
```

Get the URI of the workflow run; Which is a shortcut of:

```ps1
"$Env:GITHUB_SERVER_URL/$Env:GITHUB_REPOSITORY/actions/runs/$Env:GITHUB_RUN_ID"
```

### Parameter

*N/A*

### Output

`<String>` URI of the workflow run.
