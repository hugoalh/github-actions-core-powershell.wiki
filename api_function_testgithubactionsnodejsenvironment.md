# `Test-GitHubActionsNodeJsEnvironment`

> **👎 Deprecated:** This is officially deprecated, maybe throw warning in the latest version, and maybe remove in the future version.

> **⚠️ Important:** Do not confused with function [`Test-GitHubActionsEnvironment`](./api_function_testgithubactionsenvironment)!

- **Type:** Function
- **In Version:** v0.5.0 \~ v1.7.X

Test the current machine whether has compatible NodeJS environment; Test result always cache for reuse.

- ```ps1
  Test-GitHubActionsNodeJsEnvironment
    [-Retest]
  ```

## Parameter

### `Retest`

**\[Optional\]** `<Switch>` Whether to redo this test by ignore the cached test result.

- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌

## Output

`<Boolean>` Test result.
