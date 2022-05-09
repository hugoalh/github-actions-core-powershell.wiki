## `Write-GitHubActionsCommand`

- **Type:** Function
- **In Version:** >= v0.3.0
- **Alias:**
  - `Write-GHActionsCommand`

### Description

```ps1
Write-GitHubActionsCommand [-Command] <String> [[-Message] <String>] [[-Property] <Hashtable>]
```

Write command.

This function will be useful when GitHub Actions has new commands but this module has not included yet; This is also a major function that service remaining functions.

### Parameter

#### `Command`

`<String>` Command.

- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌

#### `Message`

**\[Optional\]** `<String = ''>` Message.

- **Position:** 1
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Content`

#### `Property`

**\[Optional\]** `<Hashtable = @{}>` Command property.

- **Position:** 2
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Alias:**
  - `Properties`

### Output

`<Void>`
