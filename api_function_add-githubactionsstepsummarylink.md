## `Add-GitHubActionsStepSummaryLink`

> **⚠ Important:** Do not confused with functions:
>
> - [`Add-GitHubActionsStepSummary`](./api_function_add-githubactionsstepsummary)
> - [`Add-GitHubActionsStepSummaryHeader`](./api_function_add-githubactionsstepsummaryheader)
> - [`Add-GitHubActionsStepSummaryImage`](./api_function_add-githubactionsstepsummaryimage)
> - [`Add-GitHubActionsStepSummarySubscriptText`](./api_function_add-githubactionsstepsummarysubscripttext)
> - [`Add-GitHubActionsStepSummarySuperscriptText`](./api_function_add-githubactionsstepsummarysuperscripttext)
> - [`Set-GitHubActionsStepSummary`](./api_function_set-githubactionsstepsummary)

- **Type:** Function
- **In Version:** >= v0.5.0
- **Alias:**
  - `Add-GitHubActionsStepSummaryHyperlink`

### Description

```ps1
Add-GitHubActionsStepSummaryLink [-Text] <String> [-Uri] <String> [-Title <String>] [-NoNewLine]
```

Add link for the step to display on the summary page of a run.

> **⚠ Important:** Not support reference link!

### Parameter

#### `NoNewLine`

**\[Optional\]** `<Switch>` Whether to not add a new line or carriage return to the content; The string representations of the input objects are concatenated to form the output, no spaces or newlines are inserted between the output strings, no newline is added after the last output string.

- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌

#### `Text`

`<String>` Text of the link.

- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌

#### `Title`

**\[Optional\]** `<String>` Title of the link.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌

#### `Uri`

`<String>` URI of the link.

- **Position:** 1
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Url`

### Output

`<Void>`
