## `Write-GitHubActionsFail`

- **Type:** Function
- **In Version:** >= v0.3.0
- **Alias:**
  - **(v0.3.X \~ v0.4.X)** `Write-GHActionsFail`

### Description

```ps1
Write-GitHubActionsFail [-Message] <String> [-File <String>] [-Line <UInt32>] [-Column <UInt32>] [-EndLine <UInt32>] [-EndColumn <UInt32>] [-Title <String>]
```

Prints an error message to the log and end the process.

### Parameter

#### `Column`

**\[Optional\]** `<UInt32>` Issue file column start.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Alias:**
  - `Col`
  - `ColStart`
  - `ColumnStart`
  - `StartCol`
  - `StartColumn`

#### `EndColumn`

**\[Optional\]** `<UInt32>` Issue file column end.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Alias:**
  - `ColEnd`
  - `ColumnEnd`
  - `EndCol`

#### `EndLine`

**\[Optional\]** `<UInt32>` Issue file line end.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Alias:**
  - `LineEnd`

#### `File`

**\[Optional\]** `<String>` Issue file path.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Path`

#### `Line`

**\[Optional\]** `<UInt32>` Issue file line start.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Alias:**
  - `LineStart`
  - `StartLine`

#### `Message`

`<String>` Message that need to log at error level.

- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Content`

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
