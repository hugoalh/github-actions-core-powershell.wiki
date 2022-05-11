## `Add-GitHubActionsProblemMatcher`

- **Type:** Function
- **In Version:** >= v0.3.0
- **Alias:**
  - `Add-GHActionsProblemMatcher`

### Description

```ps1
# Parameter Set: literal-path (>= v0.3.1)
Add-GitHubActionsProblemMatcher -LiteralPath <String[]>

# Parameter Set: path (Default)
Add-GitHubActionsProblemMatcher [-Path] <String[]>
```

Problem matchers are a way to scan the output of actions for a specified regular expression pattern and automatically surface that information prominently in the user interface, both annotations and log file decorations are created when a match is detected. For more information, please visit https://github.com/actions/toolkit/blob/main/docs/problem-matchers.md.

Problem matcher has specified schema:

```jsonc
{
  // {string} An ID field that can be used to remove or replace the problem matcher.
  "owner": "mylint",

  // [Optional] {string} Indicates the default severity, either "warning" or "error", case-insensitive; Default to "error".
  "severity": "error",

  // {object[]} Pattern.
  "pattern": [
    {
      // The regular expression pattern that provides the groups to match against.
      "regexp": "^(.+):\\sline\\s(\\d+),\\scol\\s(\\d+),\\s(Error|Warning|Info)\\s-\\s(.+)\\s\\((.+)\\)$",

      // [Optional] {number} Regular expression group number contain the file name.
      "file": 1,

      // [Optional] {number} Regular expression group number contain a filepath used to root the file (e.g. a project file).
      "fromPath": 2,

      // [Optional] {number} Regular expression group number contain the line number.
      "line": 3,

      // [Optional] {number} Regular expression group number contain the column number.
      "column": 4,

      // [Optional] {number} Regular expression group number contain the severity.
      "severity": 5,

      // [Optional] {number} Regular expression group number contain the error code.
      "code": 6,

      // {number} Regular expression group number contain the error message.
      "message": 7,

      // [Optional] {boolean} Whether to loop until a match is not found, only valid on the last pattern of a multi-pattern matcher.
      "loop": false
    }
  ]
}
```

### Parameter

#### `LiteralPath`

**(>= v0.3.1)** `<String[]>` Relative literal path to the JSON file problem matcher.

- **Parameter Set:** literal-path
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

`<String[]>` Relative path to the JSON file problem matcher.

- **Parameter Set:** path
- **Position:** 0
- **Accept Pipeline Input:** True ✔
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** True ✔
- **Alias:**
  - `File`
  - `Files`
  - `Paths`
  - `PSPath` **(v0.3.0)**
  - `PSPaths` **(v0.3.0)**

### Output

`<Void>`
