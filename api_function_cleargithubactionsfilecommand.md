# `Clear-GitHubActionsFileCommand`

- **Type:** Function
- **In Version:** >= v1.7.0
- **Alias:**
  - `Remove-GitHubActionsFileCommand`

## Description

```ps1
Clear-GitHubActionsFileCommand
  [-FileCommand] <String>
```

Clear file command.

> **🅰️ Advanced:** This function is suitable for advanced users, useful when GitHub Actions has new file commands but this module has not include yet.

## Parameter

### `FileCommand`

`<String>` File command. (LEGACY: Literal path of the file command.)

- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔️
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `LiteralPath` (LEGACY)
  - `Path` (LEGACY)

## Output

`<Void>`
