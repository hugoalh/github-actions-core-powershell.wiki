# `Clear-GitHubActionsFileCommand`

- **Type:** Function
- **In Version:** >= v1.7.0
- **Alias:**
  - `Remove-GitHubActionsFileCommand`

Clear the file command that set in the current step.

> **🅰️ Advanced**
>
> This function is suitable for advanced users, useful when GitHub Actions has new file commands but this module has not include yet.

- ```ps1
  # >= v2.0.0
  Clear-GitHubActionsFileCommand
    [-FileCommand] <String[]>
  ```
- ```ps1
  # < v2.0.0
  Clear-GitHubActionsFileCommand
    [-FileCommand] <String>
  ```

## Parameter

### `FileCommand`

- **(>= v2.0.0)** `<String[]>` File command.
- **(v1.7.X)** `<String>` File command. (LEGACY: Literal path of the file command.)

•

- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔️
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - **(>= v2.0.0)** `Command`
  - **(>= v2.0.0)** `Commands`
  - **(>= v2.0.0)** `FileCommands`
  - **(v1.7.X)** `LiteralPath` (LEGACY)
  - **(v1.7.X)** `Path` (LEGACY)

## Output

`<Void>`
