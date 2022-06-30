## `Expand-GitHubActionsToolCacheCompressedFile`

> **🧪 Experimental:** This is in testing, maybe available in the latest version and/or future version.

> **🔘 NodeJS Wrapper:** This dependents and requires NodeJS to execute.

- **Type:** Function
- **In Version:** >= v0.5.0
- **Alias:**
  - `Expand-GitHubActionsToolCacheArchive`
  - `Expand-GitHubActionsToolCacheCompressedArchive`
  - `Expand-GitHubActionsToolCacheFile`

### Description

```ps1
Expand-GitHubActionsToolCacheCompressedFile [-File] <String> [-Destination <String>] [-Method <String>] [-7zrPath <String>] [-Flag <String>]
```

Expand a compressed archive/file.

### Parameter

#### `7zrPath`

**\[Optional\]** `<String>` `7zr` path, for long path support (only when parameter `Method` is `7z`); Most `.7z` archives do not have this problem, if `.7z` archive contains very long path, pass the path to `7zr` which will gracefully handle long paths, by default `7zdec` is used because it is a very small program and is bundled with the GitHub Actions NodeJS toolkit, however it does not support long paths, `7zr` is the reduced command line interface, it is smaller than the full command line interface, and it does support long paths, at the time of this writing, it is freely available from the LZMA SDK that is available on the 7-Zip website, be sure to check the current license agreement, if `7zr` is bundled with your action, then the path to `7zr` can be pass to this function.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌

#### `Destination`

**\[Optional\]** `<String>` Expand destination path.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Target`

#### `File`

`<String>` Compressed archive/file path.

- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Source`

#### `Flag`

**\[Optional\]** `<String>` Flag to use for extraction (only when parameter `Method` is `Tar` or `Xar`).

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Flags`

#### `Method`

**\[Optional\]** `<String>` Method to expand compressed archive/file; Define this value will enforce to use defined method.

- **Accept Value:**
  - `7z`
  - `Auto`
  - `Automatic`
  - `Automatically`
  - `Tar`
  - `Xar`
  - `Zip`
- **Default Value:**
  ```ps1
  'Automatically'
  ```
- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Source`

### Output

`<String>` Expand destination path.
