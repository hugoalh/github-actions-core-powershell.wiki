# `Write-GitHubActionsFileCommand`

- **Type:** Function
- **In Version:** >= v1.2.0

Write file command to communicate with the runner machine.

> **🅰️ Advanced:** This function is suitable for advanced users, useful when GitHub Actions has new file commands but this module has not include yet.

- ```ps1
  Write-GitHubActionsFileCommand
    [-FileCommand] <String>
    [-Name] <String>
    [-Value] <String>
  ```

## Parameter

### `FileCommand`

- **(>= v1.8.0)** `<String>` File command.
- **(v1.4.X \~ v1.7.X)** `<String>` File command. (LEGACY: Literal path of the file command.)

•

- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔️
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - **(v1.2.X \~ v1.7.X)** `LiteralPath` (LEGACY)
  - **(v1.2.X \~ v1.7.X)** `Path` (LEGACY)

### `Name`

`<String>` Name.

- **Position:** 1
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔️
- **Accept Wildcard Characters:** False ❌

### `Value`

`<String>` Value.

- **Position:** 2
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔️
- **Accept Wildcard Characters:** False ❌

## Output

`<Void>`
