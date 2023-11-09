# `Add-GitHubActionsStepSummarySuperscriptText`

> **👎 Deprecated:** This is officially deprecated, maybe throw warning in the latest version, and maybe remove in the future version.

> **⚠️ Important:** Do not confused with functions:
>
> - [`Add-GitHubActionsStepSummary`](./api_function_addgithubactionsstepsummary)
> - [`Add-GitHubActionsStepSummaryHeader`](./api_function_addgithubactionsstepsummaryheader)
> - [`Add-GitHubActionsStepSummaryImage`](./api_function_addgithubactionsstepsummaryimage)
> - [`Add-GitHubActionsStepSummaryLink`](./api_function_addgithubactionsstepsummarylink)
> - [`Add-GitHubActionsStepSummarySubscriptText`](./api_function_addgithubactionsstepsummarysubscripttext)
> - [`Set-GitHubActionsStepSummary`](./api_function_setgithubactionsstepsummary)

- **Type:** Function
- **In Version:** v0.5.0 \~ v1.7.X
- **Alias:**
  - `Add-GitHubActionsStepSummarySuperscript`
- **Replace By:** [`Add-GitHubActionsSummarySuperscriptText`](./api_function_addgithubactionssummarysuperscripttext)

Add superscript text for the step to display on the summary page of a run.

- ```ps1
  Add-GitHubActionsStepSummarySuperscriptText
    [-Text] <String>
    [-NoNewLine]
  ```

## Parameter

### `NoNewLine`

**\[Optional\]** `<Switch>` Whether to not add a new line or carriage return to the content; The string representations of the input objects are concatenated to form the output, no spaces or newlines are inserted between the output strings, no newline is added after the last output string.

- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌

### `Text`

`<String>` A string that need to superscript text.

- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Input`
  - `InputObject`
  - `Object`

## Output

`<Void>`
