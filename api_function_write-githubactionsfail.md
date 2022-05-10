## `Write-GitHubActionsFail`

- **Type:** Function
- **In Version:** >= v0.3.0
- **Alias:**
  - `Write-GHActionsFail`

### Description

```ps1
Write-GitHubActionsFail [-Message] <String> [-File <String>] [-Line <UInt>] [-Column <UInt>] [-EndLine <UInt>] [-EndColumn <UInt>] [-Title <String>]
```

Prints an error message to the log and end the process.

### Parameter

#### `Message`

`<String>` Message that need to log at error level.

- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Content`

#### `File`

**\[Optional\]** `<String>` Issue file path.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Path`

#### `Line`

**\[Optional\]** `<UInt>` Issue file line start.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Alias:**
  - `LineStart`
  - `StartLine`

#### `Column`

**\[Optional\]** `<UInt>` Issue file column start.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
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
- **Accept Pipeline Input By Property Name:** False ❌
- **Alias:**
  - `LineEnd`

#### `EndColumn`

**\[Optional\]** `<UInt>` Issue file column end.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Alias:**
  - `ColEnd`
  - `ColumnEnd`
  - `EndCol`

#### `Title`

**\[Optional\]** `<String>` Issue title.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Header`

### Output

`<Void>`
