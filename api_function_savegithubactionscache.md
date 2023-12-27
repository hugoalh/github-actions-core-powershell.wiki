# `Save-GitHubActionsCache`

> **👀 Looking For Something Else**
>
> [Looking for legacy `Save-GitHubActionsCache`? That is moved to here!](./legacy_api_function_savegithubactionscache)

> **🔘 NodeJS Wrapper**
>
> This dependents and requires NodeJS to invoke.

- **Type:** Function
- **In Version:** >= v2.0.0
- **Alias:**
  - `Export-GitHubActionsCache`

Save cache to share with the future jobs and/or workflows.

- ```ps1
  Save-GitHubActionsCache
    [-Path] <String[]>
    [-Key] <String>
    [-UploadChunkSize <UInt32>]
    [-UploadConcurrency <Byte>]
  ```

## Parameter

### `Key`

`<String>` Key of the cache.

- **Position:** 1
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔️
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Name`

### `Path`

`<String[]>` Paths of the cache, support Glob.

- **Position:** 0
- **Accept Pipeline Input:** True ✔️
- **Accept Pipeline Input By Property Name:** True ✔️
- **Accept Wildcard Characters:** True ✔️
- **Alias:**
  - `Paths`

### `UploadChunkSize`

**\[Optional\]** `<UInt32>` Maximum chunk size for upload the cache, by byte.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔️
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `ChunkSize`
  - `ChunkSizes`
  - `UploadChunkSizes`

### `UploadConcurrency`

**\[Optional\]** `<Byte>` Number of parallel uploads of the cache.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔️
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Concurrency`

## Output

`<UInt64>` ID of the cache.
