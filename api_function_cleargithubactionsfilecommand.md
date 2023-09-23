# `Clear-GitHubActionsFileCommand`

- **Type:** Function
- **In Version:** >= v1.7.0
- **Alias:**
  - `Remove-GitHubActionsFileCommand`

Clear file command.

> **🅰️ Advanced:** This function is suitable for advanced users, useful when GitHub Actions has new file commands but this module has not include yet.

- ```ps1
  Clear-GitHubActionsFileCommand
    [-FileCommand] <String>
  ```

## Parameter

### `FileCommand`

- **(>= v1.8.0)** `<String>` File command.
- **(v1.7.X)** `<String>` File command. (LEGACY: Literal path of the file command.)

•

- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔️
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - **(v1.7.X)** `LiteralPath` (LEGACY)
  - **(v1.7.X)** `Path` (LEGACY)

## Output

`<Void>`
