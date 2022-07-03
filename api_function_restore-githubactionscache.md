## `Restore-GitHubActionsCache`

> **🧪 Experimental:** This is in testing, maybe available in the latest version and/or future version.

> **🔘 NodeJS Wrapper:** This dependents and requires NodeJS to execute.

- **Type:** Function
- **In Version:** >= v0.5.0
- **Alias:**
  - `Import-GitHubActionsCache`

### Description

```ps1
# Parameter Set: LiteralPath
Restore-GitHubActionsCache [-Key] <String[]> -LiteralPath <String[]> [-NotUseAzureSdk] [-DownloadConcurrency <Byte>] [-Timeout <UInt16>]

# Parameter Set: Path (Default)
Restore-GitHubActionsCache [-Key] <String[]> [-Path] <String[]> [-NotUseAzureSdk] [-DownloadConcurrency <Byte>] [-Timeout <UInt16>]
```

Restore cache that shared data from previous job in the same workflow.

### Parameter

#### `DownloadConcurrency`

**\[Optional\]** `<Byte>` Number of parallel downloads (only for Azure SDK), in range 1\~16.

- **Parameter Set:**
  - LiteralPath
  - Path
- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Concurrency`

#### `Key`

`<String[]>` Cache key.

- **Parameter Set:**
  - LiteralPath
  - Path
- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Keys`
  - `Name`
  - `Names`

#### `LiteralPath`

`<String[]>` Cache destination literal path.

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

#### `NotUseAzureSdk`

**\[Optional\]** `<Switch>` Do not use Azure Blob SDK to download caches that are stored on Azure Blob Storage, this maybe affect reliability and performance.

- **Parameter Set:**
  - LiteralPath
  - Path
- **Position:** Named
- **Accept Pipeline Input By Property Name:** True ✔
- **Alias:**
  - `NoAzureSdk`

#### `Path`

`<String[]>` Cache destination path.

- **Parameter Set:** Path
- **Position:** 1
- **Accept Pipeline Input:** True ✔
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** True ✔
- **Alias:**
  - `File`
  - `Files`
  - `Paths`

#### `Timeout`

**\[Optional\]** `<UInt16>` Maximum time for each download request, by seconds (only for Azure SDK), in range 5\~900.

- **Parameter Set:**
  - LiteralPath
  - Path
- **Position:** Named
- **Accept Pipeline Input By Property Name:** True ✔

### Output

`<String>` The key of the cache hit.
