## `Set-GitHubActionsStepSummary`

> **⚠ Important:** Do not confused with function [`Add-GitHubActionsStepSummary`](./api_function_add-githubactionsstepsummary#Add-GitHubActionsStepSummary)!

- **Type:** Function
- **In Version:** >= v0.3.0
- **Alias:**
  - `Add-GHActionsStepSummary`

### Description

```ps1
Set-GitHubActionsStepSummary [[-Value] <String[]>]
```

Set some GitHub flavored Markdown for step so that it will be displayed on the summary page of a run; Can use to display and group unique content, such as test result summaries, so that viewing the result of a run does not need to go into the logs to see important information related to the run, such as failures. When a run's job finishes, the summaries for all steps in a job are grouped together into a single job summary and are shown on the run summary page. If multiple jobs generate summaries, the job summaries are ordered by job completion time.

### Parameter

#### `Value`

**\[Optional\]** `<String[] = @('')>` Content.

- **Position:** 0
- **Accept Pipeline Input:** True ✔
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Content`

### Output

`<Void>`
