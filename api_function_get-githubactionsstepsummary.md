## `Get-GitHubActionsStepSummary`

- **Type:** Function
- **In Version:** >= v0.3.1
- **Alias:**
  - `Get-GHActionsStepSummary`

### Description

```ps1
# Parameter Set: content (Default)
Get-GitHubActionsStepSummary [-Raw]

# Parameter Set: sizes
Get-GitHubActionsStepSummary -Sizes
```

Get step summary that added and/or setted from functions [`Add-GitHubActionsStepSummary`](./api_function_add-githubactionsstepsummary#Add-GitHubActionsStepSummary) and [`Set-GitHubActionsStepSummary`](./api_function_set-githubactionsstepsummary#Set-GitHubActionsStepSummary).

### Parameter

#### `Raw`

**\[Optional\]** `<Switch>` Ignore newline characters and return the entire contents of a file in one string with the newlines preserved. By default, newline characters in a file are used as delimiters to separate the input into an array of strings.

- **Parameter Set:** content
- **Position:** Named

#### `Sizes`

`<Switch>` Get step summary sizes instead of the content.

- **Parameter Set:** sizes
- **Position:** Named
- **Alias:**
  - `Size`

### Output

- **content:** `<String>` When with parameter `Raw`.
- **content:** `<String[]>` When without parameter `Raw`.
- **sizes:** `<UInt>`
