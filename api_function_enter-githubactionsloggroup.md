## `Enter-GitHubActionsLogGroup`

- **Type:** Function
- **In Version:** >= v0.3.0
- **Alias:**
  - `Enter-GHActionsGroup`
  - `Enter-GHActionsLogGroup`
  - `Enter-GitHubActionsGroup`

### Description

```ps1
Enter-GitHubActionsLogGroup [-Title] <String>
```

Create an expandable group in the log; Anything write to the log between functions `Enter-GitHubActionsLogGroup` and [`Exit-GitHubActionsLogGroup`](./api_function_exit-githubactionsloggroup#Exit-GitHubActionsLogGroup) are inside an expandable group in the log.

### Parameter

#### `Title`

`<String[]>` System path.

- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Header`
  - `Message`

### Output

`<Void>`
