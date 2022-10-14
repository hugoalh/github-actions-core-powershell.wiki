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

Add image for the step to display on the summary page of a run.

> **⚠ Important:** Not support reference image!

### Parameter

#### `AlternativeText`

**\[Optional\]** `<String>` Alternative text of the image.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `AltText`

#### `Height`

**\[Optional\]** `<Int32>` Height of the image, by pixels (px).

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌

#### `NoNewLine`

**\[Optional\]** `<Switch>` Whether to not add a new line or carriage return to the content; The string representations of the input objects are concatenated to form the output, no spaces or newlines are inserted between the output strings, no newline is added after the last output string.

- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌

#### `Title`

**\[Optional\]** `<String>` Title of the image.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌

#### `Uri`

`<String>` URI of the image.

- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Url`

#### `Width`

**\[Optional\]** `<Int32>` Width of the image, by pixels (px).

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌

### Output

`<Void>`
