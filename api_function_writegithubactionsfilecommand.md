# `Write-GitHubActionsFileCommand`

- **Type:** Function
- **In Version:** >= v1.2.0

## Description

```ps1
Write-GitHubActionsFileCommand
  [-FileCommand] <String>
  [-Name] <String>
  [-Value] <String>
```

Write file command to communicate with the runner machine.

> **🅰️ Advanced:** This function is suitable for advanced users, useful when GitHub Actions has new file commands but this module has not include yet.

## Parameter

### `FileCommand`

**(>= v1.4.0)** `<String>` File command. (LEGACY: Literal path of the file command.)

- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔️
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - **(>= v1.2.0)** `LiteralPath` (LEGACY)
  - **(>= v1.2.0)** `Path` (LEGACY)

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
