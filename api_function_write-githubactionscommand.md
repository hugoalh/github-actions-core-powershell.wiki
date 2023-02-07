## `Write-GitHubActionsCommand`

- **Type:** Function
- **In Version:** >= v0.3.0

### Description

```ps1
Write-GitHubActionsCommand [-Command] <String> [[-Value] <String>] [[-Parameter] <Hashtable>]
```

Write command to communicate with the runner machine.

> **🅰️ Advanced:** This function is suitable for advanced users, useful when GitHub Actions has new commands but this module has not include yet.

### Parameter

#### `Command`

`<String>` Command.

- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌

#### `Parameter`

**\[Optional\]** `<Hashtable>` Parameters of the command.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Alias:**
  - `Parameters`
  - `Properties`
  - `Property`

#### `Value`

**\[Optional\]** `<String>` Value of the command.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Content`
  - `Message`

### Output

`<Void>`
