## `Enter-GitHubActionsLogGroup`

- **Type:** Function
- **In Version:** >= v0.3.0
- **Alias:**
  - **(v0.3.X \~ v0.4.X)** `Enter-GHActionsGroup`
  - **(v0.3.X \~ v0.4.X)** `Enter-GHActionsLogGroup`
  - `Enter-GitHubActionsGroup`

### Description

```ps1
Enter-GitHubActionsLogGroup [-Title] <String>
```

Create an expandable group in the log; Anything write to the log between functions `Enter-GitHubActionsLogGroup` and [`Exit-GitHubActionsLogGroup`](./api_function_exit-githubactionsloggroup#Exit-GitHubActionsLogGroup) are inside this expandable group in the log.

### Parameter

#### `Title`

`<String>` Title of the log group.

- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Header`
  - **(v0.3.X \~ v0.4.X)** `Message`
  - **(>= v0.5.0)** `Summary`

### Output

`<Void>`
