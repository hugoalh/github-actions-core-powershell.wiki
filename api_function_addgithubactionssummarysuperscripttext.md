# `Add-GitHubActionsSummarySuperscriptText`

> **⚠️ Important:** Do not confused with functions:
>
> - [`Add-GitHubActionsSummary`](./api_function_addgithubactionssummary)
> - [`Add-GitHubActionsSummaryHeader`](./api_function_addgithubactionssummaryheader)
> - [`Add-GitHubActionsSummaryImage`](./api_function_addgithubactionssummaryimage)
> - [`Add-GitHubActionsSummaryLink`](./api_function_addgithubactionssummarylink)
> - [`Add-GitHubActionsSummarySubscriptText`](./api_function_addgithubactionssummarysubscripttext)
> - [`Set-GitHubActionsSummary`](./api_function_setgithubactionssummary)

- **Type:** Function
- **In Version:** >= v0.5.0
- **Alias:**
  - `Add-GitHubActionsSummarySuperscript`

Add superscript text for the current step to display on the summary page of a run.

- ```ps1
  Add-GitHubActionsSummarySuperscriptText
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
