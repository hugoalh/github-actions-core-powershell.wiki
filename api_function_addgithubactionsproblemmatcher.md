# `Add-GitHubActionsProblemMatcher`

- **Type:** Function
- **In Version:** >= v0.3.0

Add problem matcher to scan the logs by specified regular expression patterns and automatically surface that information prominently in the user interface, both annotation and log decoration will create when a match is detected. For more information, please visit https://github.com/actions/toolkit/blob/main/docs/problem-matchers.md.

- ```ps1
  # Parameter Set: Path (Default)
  Add-GitHubActionsProblemMatcher
    [-Path] <String[]>
  ```
- ```ps1
  # Parameter Set: LiteralPath
  Add-GitHubActionsProblemMatcher
    -LiteralPath <String[]>
  ```

## Parameter

### `LiteralPath`

`<String[]>` Literal paths of the JSON problem matcher files.

- **Parameter Set:** LiteralPath
- **Position:** Named
- **Accept Pipeline Input:** True ✔️
- **Accept Pipeline Input By Property Name:** True ✔️
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `LiteralFile`
  - `LiteralFiles`
  - `LiteralPaths`
  - `LP`
  - `PSPath`
  - `PSPaths`

### `Path`

`<String[]>` Paths of the JSON problem matcher files.

- **Parameter Set:** Path
- **Position:** 0
- **Accept Pipeline Input:** True ✔️
- **Accept Pipeline Input By Property Name:** True ✔️
- **Accept Wildcard Characters:** True ✔️
- **Alias:**
  - `File`
  - `Files`
  - `Paths`

## Output

`<Void>`
