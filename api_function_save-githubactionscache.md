## `Save-GitHubActionsCache`

> **🧪 Experimental:** This is in testing, maybe available in the latest version and/or future version.

> **🔘 NodeJS Wrapper:** This dependents and requires NodeJS to execute.

- **Type:** Function
- **In Version:** >= v0.5.0
- **Alias:**
  - `Export-GitHubActionsCache`

### Description

```ps1
# Parameter Set: LiteralPath
Restore-GitHubActionsCache [-Key] <String> -LiteralPath <String[]> [-UploadChunkSizes <UInt32>] [-UploadConcurrency <Byte>]

# Parameter Set: Path (Default)
Restore-GitHubActionsCache [-Key] <String> [-Path] <String[]> [-UploadChunkSizes <UInt32>] [-UploadConcurrency <Byte>]
```

Save cache to persist data and/or share with another job in the same workflow.

### Parameter

#### `Key`

`<String>` Cache key.

- **Parameter Set:**
  - LiteralPath
  - Path
- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Name`

#### `LiteralPath`

`<String[]>` Cache literal path.

- **Parameter Set:** LiteralPath
- **Position:** Named
- **Accept Pipeline Input:** True ✔
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `LiteralFile`
  - `LiteralFiles`
  - `LiteralPaths`
  - `LP`
  - `PSPath`
  - `PSPaths`

#### `Path`

`<String[]>` Cache path.

- **Parameter Set:** Path
- **Position:** 1
- **Accept Pipeline Input:** True ✔
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** True ✔
- **Alias:**
  - `File`
  - `Files`
  - `Paths`

#### `UploadChunkSizes`

**\[Optional\]** `<UInt32>` Maximum chunk size, by KB, in range 1KB\~1GB (i.e.: 1\~1048576).

- **Parameter Set:**
  - LiteralPath
  - Path
- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `ChunkSize`
  - `ChunkSizes`
  - `UploadChunkSize`

#### `UploadConcurrency`

**\[Optional\]** `<Byte>` Number of parallel uploads, in range 1\~16.

- **Parameter Set:**
  - LiteralPath
  - Path
- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Concurrency`

### Output

`<String>` The key of the cache hit.
