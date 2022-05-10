## `Set-GitHubActionsState`

- **Type:** Function
- **In Version:** >= v0.3.0
- **Alias:**
  - `Save-GHActionsState`
  - `Save-GitHubActionsState`
  - `Set-GHActionsState`

### Description

```ps1
# Parameter Set: Multiple (Default)
Set-GitHubActionsState [-InputObject] <Hashtable>

# Parameter Set: Single
Set-GitHubActionsState [-Name] <String> [[-Value] <String>]
```

Set state.

### Parameter

#### `InputObject`

`<Hashtable>` States.

- **Parameter Set:** Multiple
- **Position:** 0
- **Accept Pipeline Input:** True ✔
- **Accept Pipeline Input By Property Name:** False ❌
- **Alias:**
  - `Input`
  - `Object`

#### `Name`

`<String>` Name of the state.

- **Parameter Set:** Single
- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Key`

#### `Value`

**\[Optional\]** `<String = ''>` Value of the state.

- **Parameter Set:** Single
- **Position:** 1
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌

### Output

`<Void>`
