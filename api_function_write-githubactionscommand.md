## `Write-GitHubActionsCommand`

- **Type:** Function
- **In Version:** >= v0.3.0
- **Alias:**
  - **(v0.3.X \~ v0.4.X)** `Write-GHActionsCommand`

### Description

```ps1
Write-GitHubActionsCommand [-Command] <String> [[-Value] <String>] [[-Parameter] <Hashtable>]
```

Write command to communicate with the runner machine.

> **ℹ Notice:**
>
> - This function services most of the major functions.
> - This function will be useful when GitHub Actions has new commands but this module has not include yet.

### Parameter

#### `Command`

`<String>` Command.

- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌

#### `Value`

**\[Optional\]** `<String>` Command value.

- **Position:**
  - **(>= v0.5.0)** Named
  - **(v0.3.X \~ v0.4.X)** 1
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Content`
  - `Message`

#### `Parameter`

**\[Optional\]** `<Hashtable>` Command parameters.

- **Position:**
  - **(>= v0.5.0)** Named
  - **(v0.3.X \~ v0.4.X)** 2
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Alias:**
  - `Parameters`
  - `Properties`
  - `Property`

### Output

`<Void>`
