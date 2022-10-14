## `Add-GitHubActionsStepSummary`

> **⚠ Important:** Do not confused with functions:
>
> - [`Add-GitHubActionsStepSummaryHeader`](./api_function_add-githubactionsstepsummaryheader#Add-GitHubActionsStepSummaryHeader)
> - [`Add-GitHubActionsStepSummaryImage`](./api_function_add-githubactionsstepsummaryimage#Add-GitHubActionsStepSummaryImage)
> - [`Add-GitHubActionsStepSummaryLink`](./api_function_add-githubactionsstepsummarylink#Add-GitHubActionsStepSummaryLink)
> - [`Add-GitHubActionsStepSummarySubscriptText`](./api_function_add-githubactionsstepsummarysubscripttext#Add-GitHubActionsStepSummarySubscriptText)
> - [`Add-GitHubActionsStepSummarySuperscriptText`](./api_function_add-githubactionsstepsummarysuperscripttext#Add-GitHubActionsStepSummarySuperscriptText)
> - [`Set-GitHubActionsStepSummary`](./api_function_set-githubactionsstepsummary#Set-GitHubActionsStepSummary)

- **Type:** Function
- **In Version:** >= v0.3.0
- **Alias:**
  - `Add-GitHubActionsStepSummaryRaw`

### Description

```ps1
Add-GitHubActionsStepSummary [-Value] <String[]> [-NoNewLine]
```

Add some GitHub flavored Markdown for the step to display on the summary page of a run.

Can use to display and group unique content, such as test result summaries, so that viewing the result of a run does not need to go into the logs to see important information related to the run, such as failures.

When a run's job finished, the summaries for all steps in a job are grouped together into a single job summary and are shown on the run summary page. If multiple jobs generate summaries, the job summaries are ordered by job completion time.

### Parameter

#### `NoNewLine`

**\[Optional\]** `<Switch>` Whether to not add a new line or carriage return to the content; The string representations of the input objects are concatenated to form the output, no spaces or newlines are inserted between the output strings, no newline is added after the last output string.

- **Position:** Named
- **Accept Pipeline Input By Property Name:**
  - **(>= v1.1.0)** True ✔
  - **(< v1.1.0)** False ❌

#### `Value`

`<String[]>` Contents of the step summary.

- **Position:** 0
- **Accept Pipeline Input:** True ✔
- **Accept Pipeline Input By Property Name:**
  - **(>= v1.1.0)** True ✔
  - **(< v1.1.0)** False ❌
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Content`

### Output

`<Void>`
