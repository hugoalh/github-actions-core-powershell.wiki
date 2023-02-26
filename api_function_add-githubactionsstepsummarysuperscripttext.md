## `Add-GitHubActionsStepSummarySuperscriptText`

> **⚠ Important:** Do not confused with functions:
>
> - [`Add-GitHubActionsStepSummary`](./api_function_add-githubactionsstepsummary)
> - [`Add-GitHubActionsStepSummaryHeader`](./api_function_add-githubactionsstepsummaryheader)
> - [`Add-GitHubActionsStepSummaryImage`](./api_function_add-githubactionsstepsummaryimage)
> - [`Add-GitHubActionsStepSummaryLink`](./api_function_add-githubactionsstepsummarylink)
> - [`Add-GitHubActionsStepSummarySubscriptText`](./api_function_add-githubactionsstepsummarysubscripttext)
> - [`Set-GitHubActionsStepSummary`](./api_function_set-githubactionsstepsummary)

- **Type:** Function
- **In Version:** >= v0.5.0
- **Alias:**
  - `Add-GitHubActionsStepSummarySuperscript`

### Description

```ps1
Add-GitHubActionsStepSummarySuperscriptText [-Text] <String> [-NoNewLine]
```

Add superscript text for the step to display on the summary page of a run.

### Parameter

#### `NoNewLine`

**\[Optional\]** `<Switch>` Whether to not add a new line or carriage return to the content; The string representations of the input objects are concatenated to form the output, no spaces or newlines are inserted between the output strings, no newline is added after the last output string.

- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌

#### `Text`

`<String>` A string that need to superscript text.

- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Input`
  - `InputObject`
  - `Object`

### Output

`<Void>`
