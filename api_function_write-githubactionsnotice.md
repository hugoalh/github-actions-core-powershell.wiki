## `Write-GitHubActionsNotice`

- **Type:** Function
- **In Version:** >= v0.3.0
- **Alias:**
  - `Write-GHActionsNote`
  - `Write-GHActionsNotice`
  - `Write-GitHubActionsNote`

### Description

```ps1
Write-GitHubActionsNotice [-Message] <String> [-File <String>] [-Line <UInt>] [-Column <UInt>] [-EndLine <UInt>] [-EndColumn <UInt>] [-Title <String>]
```

Prints a notice message to the log.

### Parameter

#### `Message`

`<String>` Message that need to log at notice level.

- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Content`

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

#### `EndLine`

**\[Optional\]** `<UInt>` Issue file line end.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Alias:**
  - `LineEnd`

#### `EndColumn`

**\[Optional\]** `<UInt>` Issue file column end.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Alias:**
  - `ColEnd`
  - `ColumnEnd`
  - `EndCol`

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
