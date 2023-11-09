# `Add-GitHubActionsStepSummaryHeader`

> **⚠️ Important:** Do not confused with functions:
>
> - [`Add-GitHubActionsSummary`](./api_function_addgithubactionssummary)
> - [`Add-GitHubActionsSummaryImage`](./api_function_addgithubactionssummaryimage)
> - [`Add-GitHubActionsSummaryLink`](./api_function_addgithubactionssummarylink)
> - [`Add-GitHubActionsSummarySubscriptText`](./api_function_addgithubactionssummarysubscripttext)
> - [`Add-GitHubActionsSummarySuperscriptText`](./api_function_addgithubactionssummarysuperscripttext)
> - [`Set-GitHubActionsSummary`](./api_function_setgithubactionssummary)

- **Type:** Function
- **In Version:** >= v0.5.0

Add header for the current step to display on the summary page of a run.

- ```ps1
  Add-GitHubActionsStepSummaryHeader
    [-Level] <Byte>
    [-Header] <String>
  ```

## Parameter

### `Header`

`<String>` Title of the header.

- **Position:** 1
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Title`
  - `Value`

### `Level`

`<Byte>` Level of the header, in range 1\~6.

- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌

## Output

`<Void>`
