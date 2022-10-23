## `Test-GitHubActionsNodeJsEnvironment`

> **⚠ Important:** Do not confused with function [`Test-GitHubActionsEnvironment`](./api_function_test-githubactionsenvironment#Test-GitHubActionsEnvironment)!

- **Type:** Function
- **In Version:** >= v0.5.0

### Description

```ps1
Test-GitHubActionsNodeJsEnvironment [-ReinstallDependencies] [-Retest]
```

Test the current machine whether has compatible NodeJS and NPM environment, and has dependencies ready; Test result always cache for reuse.

### Parameter

#### `ReinstallDependencies`

**\[Optional\]** `<Switch>` Whether to force reinstall dependencies even though available.

- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌
- **Alias:**
  - `Reinstall`
  - `ReinstallDependency`
  - `ReinstallPackage`
  - `ReinstallPackages`

#### `Retest`

**\[Optional\]** `<Switch>` Whether to redo this test, ignore the cached test result.

- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌

### Output

`<Boolean>` Test result.
