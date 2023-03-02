## `Add-GitHubActionsStepSummaryHeader`

> **⚠ Important:** Do not confused with functions:
>
> - [`Add-GitHubActionsStepSummary`](./api_function_addgithubactionsstepsummary)
> - [`Add-GitHubActionsStepSummaryImage`](./api_function_addgithubactionsstepsummaryimage)
> - [`Add-GitHubActionsStepSummaryLink`](./api_function_addgithubactionsstepsummarylink)
> - [`Add-GitHubActionsStepSummarySubscriptText`](./api_function_addgithubactionsstepsummarysubscripttext)
> - [`Add-GitHubActionsStepSummarySuperscriptText`](./api_function_addgithubactionsstepsummarysuperscripttext)
> - [`Set-GitHubActionsStepSummary`](./api_function_setgithubactionsstepsummary)

- **Type:** Function
- **In Version:** >= v0.5.0

### Description

```ps1
Add-GitHubActionsStepSummaryHeader [-Level] <Byte> [-Header] <String>
```

Add header for the step to display on the summary page of a run.

### Parameter

#### `Header`

`<String>` Title of the header.

- **Position:** 1
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Title`
  - `Value`

#### `Level`

`<Byte>` Level of the header, in range 1\~6.

- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌

### Output

`<Void>`
