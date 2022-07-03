## `Add-GitHubActionsStepSummaryImage`

> **⚠ Important:** Do not confused with functions:
>
> - [`Add-GitHubActionsStepSummary`](./api_function_add-githubactionsstepsummary#Add-GitHubActionsStepSummary)
> - [`Add-GitHubActionsStepSummaryHeader`](./api_function_add-githubactionsstepsummaryheader#Add-GitHubActionsStepSummaryHeader)
> - [`Add-GitHubActionsStepSummaryLink`](./api_function_add-githubactionsstepsummarylink#Add-GitHubActionsStepSummaryLink)
> - [`Add-GitHubActionsStepSummarySubscriptText`](./api_function_add-githubactionsstepsummarysubscripttext#Add-GitHubActionsStepSummarySubscriptText)
> - [`Add-GitHubActionsStepSummarySuperscriptText`](./api_function_add-githubactionsstepsummarysuperscripttext#Add-GitHubActionsStepSummarySuperscriptText)
> - [`Set-GitHubActionsStepSummary`](./api_function_set-githubactionsstepsummary#Set-GitHubActionsStepSummary)

- **Type:** Function
- **In Version:** >= v0.5.0
- **Alias:**
  - `Add-GitHubActionsStepSummaryPicture`

### Description

```ps1
Add-GitHubActionsStepSummaryImage [-Uri] <String> [-Title <String>] [-AlternativeText <String>] [-Width <Int32>] [-Height <Int32>] [-NoNewLine]
```

Add image for step so that it will display on the summary page of a run.

> **⚠ Important:** Not support reference image!

### Parameter

#### `AlternativeText`

**\[Optional\]** `<String>` Image alternative text.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `AltText`

#### `Height`

**\[Optional\]** `<Int32>` Image height.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌

#### `NoNewLine`

**\[Optional\]** `<Switch>` Do not add a new line or carriage return to the content, the string representations of the input objects are concatenated to form the output, no spaces or newlines are inserted between the output strings, no newline is added after the last output string.

- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌

#### `Title`

**\[Optional\]** `<String>` Image title, by pixels (px).

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌

#### `Uri`

`<String>` Image URI.

- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Url`

#### `Width`

**\[Optional\]** `<Int32>` Image width, by pixels (px).

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌

### Output

`<Void>`
