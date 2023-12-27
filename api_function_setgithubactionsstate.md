# `Set-GitHubActionsState`

> **👀 Looking For Something Else**
>
> [Looking for legacy `Set-GitHubActionsState`? That is moved to here!](./legacy_api_function_setgithubactionsstate)

- **Type:** Function
- **In Version:** >= v2.0.0
- **Alias:**
  - `Save-GitHubActionsState`

Set state.

- ```ps1
  Set-GitHubActionsState
    [-Name] <String>
    [-Value] <String>
    [-Optimize]
  ```

## Parameter

### `Name`

`<String>` Name of the state.

- **Parameter Set:** Single
- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔️
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Key`

### `Optimize`

**\[Optional\]** Whether to have an optimize operation by replace exist command instead of add command directly.

- **Position:** Named
- **Accept Pipeline Input By Property Name:** True ✔️

### `Value`

`<String>` Value of the state.

- **Parameter Set:** Single
- **Position:** 1
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔️
- **Accept Wildcard Characters:** False ❌

## Output

`<Void>`
