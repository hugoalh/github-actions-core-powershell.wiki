# `Write-GitHubActionsFileCommand`

- **Type:** Function
- **In Version:** >= v1.2.0

Write file command for the current step.

> **🅰️ Advanced**
>
> This function is suitable for advanced users, useful when GitHub Actions has new file commands but this module has not include yet.

- ```ps1
  Write-GitHubActionsFileCommand
    [-FileCommand] <String>
    [-Name] <String>
    [-Value] <String>
    [-Optimize]
  ```

## Parameter

### `FileCommand`

- **(>= v2.0.0)** `<String>` File command.
- **(v1.4.X \~ v1.7.X)** `<String>` File command. (LEGACY: Literal path of the file command.)

•

- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:**
  - **(>= v2.0.0)** False ❌
  - **(< v2.0.0)** True ✔️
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

### `Optimize`

**(>= v2.0.0) \[Optional\]** Whether to have an optimize operation by replace exist command instead of add command directly.

- **Position:** Named
- **Accept Pipeline Input By Property Name:** True ✔️

### `Value`

`<String>` Value.

- **Position:** 2
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔️
- **Accept Wildcard Characters:** False ❌

## Output

`<Void>`
