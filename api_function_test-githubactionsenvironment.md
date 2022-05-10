## `Test-GitHubActionsEnvironment`

- **Type:** Function
- **In Version:** >= v0.3.0
- **Alias:**
  - `Test-GHActionsEnvironment`

### Description

```ps1
Test-GitHubActionsEnvironment [-Require]
```

Test the current process is executing inside the GitHub Actions environment.

### Parameter

#### `Require`

**\[Optional\]** `<Switch>` Whether the requirement is require; If required and not fulfill, will throw an error.

- **Position:** Named
- **Alias:**
  - `Force`
  - `Forced`
  - `Required`

### Output

`<Boolean>`
