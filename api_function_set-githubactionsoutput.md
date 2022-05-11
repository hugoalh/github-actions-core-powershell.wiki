## `Set-GitHubActionsOutput`

- **Type:** Function
- **In Version:** >= v0.3.0
- **Alias:**
  - `Set-GHActionsOutput`

### Description

```ps1
# Parameter Set: multiple (Default)
Set-GitHubActionsOutput [-InputObject] <Hashtable>

# Parameter Set: single
Set-GitHubActionsOutput [-Name] <String> [[-Value] <String>]
```

Set output.

### Parameter

#### `InputObject`

`<Hashtable>` Outputs.

- **Parameter Set:** multiple
- **Position:** 0
- **Accept Pipeline Input:** True ✔
- **Accept Pipeline Input By Property Name:** False ❌
- **Alias:**
  - `Input`
  - `Object`

#### `Name`

`<String>` Name of the output.

- **Parameter Set:** single
- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Key`

#### `Value`

**\[Optional\]** `<String = ''>` Value of the output.

- **Parameter Set:** single
- **Position:** 1
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌

### Output

`<Void>`
