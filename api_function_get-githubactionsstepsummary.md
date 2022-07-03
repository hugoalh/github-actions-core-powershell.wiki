## `Get-GitHubActionsStepSummary`

- **Type:** Function
- **In Version:** >= v0.3.1
- **Alias:**
  - **(v0.3.X \~ v0.4.X)** `Get-GHActionsStepSummary`

### Description

```ps1
# Parameter Set: Content (Default)
Get-GitHubActionsStepSummary [-Raw]

# Parameter Set: Sizes
Get-GitHubActionsStepSummary -Sizes
```

Get step summary that previously added/setted from functions [`Add-GitHubActionsStepSummary`](./api_function_add-githubactionsstepsummary#Add-GitHubActionsStepSummary) and [`Set-GitHubActionsStepSummary`](./api_function_set-githubactionsstepsummary#Set-GitHubActionsStepSummary).

### Parameter

#### `Raw`

**\[Optional\]** `<Switch>` Ignore newline characters and return the entire contents of a file in one string with the newlines preserved; By default, newline characters in a file are used as delimiters to separate the input into an array of strings.

- **Parameter Set:** Content
- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌
- **Alias:**
  - **(>= v0.5.0)** `Content`

#### `Sizes`

`<Switch>` Get step summary sizes instead of the content.

- **Parameter Set:** Sizes
- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌
- **Alias:**
  - `Size`

### Output

- **Content:** `<String>` Step summary with the entire contents in one string.
- **Content:** `<String[]>` Step summary with separate contents in multiple string by newline characters.
- **Sizes:** `<UInt32>` Step summary sizes.
