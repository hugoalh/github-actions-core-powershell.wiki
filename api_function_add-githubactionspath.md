## `Add-GitHubActionsPATH`

- **Type:** Function
- **In Version:** >= v0.3.0
- **Alias:**
  - `Add-GHActionsPATH`

### Description

```ps1
Add-GitHubActionsPATH [-Path] <String[]> [-NoValidator]
```

Add directory to the system `PATH` variable and automatically makes it available to all subsequent actions in the current job; The currently running action cannot access the updated path variables.

### Parameter

#### `Path`

`<String[]>` System path.

- **Position:** 0
- **Accept Pipeline Input:** True ✔
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Paths`

#### `NoValidator`

**\[Optional\]** `<Switch>` Disable validator to not check the path is valid or not.

- **Position:** Named
- **Alias:**
  - `NoValidate`
  - `SkipValidate`
  - `SkipValidator`

### Output

`<Void>`
