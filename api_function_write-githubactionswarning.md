## `Write-GitHubActionsWarning`

- **Type:** Function
- **In Version:** >= v0.3.0
- **Alias:**
  - `Write-GHActionsWarn`
  - `Write-GHActionsWarning`
  - `Write-GitHubActionsWarn`

### Description

```ps1
Write-GitHubActionsWarning [-Message] <String> [-File <String>] [-Line <UInt>] [-Column <UInt>] [-EndLine <UInt>] [-EndColumn <UInt>] [-Title <String>]
```

Prints a warning message to the log.

### Parameter

#### `Column`

**\[Optional\]** `<UInt>` Issue file column start.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Alias:**
  - `Col`
  - `ColStart`
  - `ColumnStart`
  - `StartCol`
  - `StartColumn`

#### `EndColumn`

**\[Optional\]** `<UInt>` Issue file column end.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Alias:**
  - `ColEnd`
  - `ColumnEnd`
  - `EndCol`

#### `EndLine`

**\[Optional\]** `<UInt>` Issue file line end.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Alias:**
  - `LineEnd`

#### `File`

**\[Optional\]** `<String>` Issue file path.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Path`

#### `Line`

**\[Optional\]** `<UInt>` Issue file line start.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Alias:**
  - `LineStart`
  - `StartLine`

#### `Message`

`<String>` Message that need to log at warning level.

- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Content`

#### `Title`

**\[Optional\]** `<String>` Issue title.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Header`

### Output

`<Void>`
