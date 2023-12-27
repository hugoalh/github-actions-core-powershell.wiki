# `Set-GitHubActionsOutput`

> **👎 Deprecated**
>
> This is officially deprecated, maybe throw warning in the latest version, and maybe remove in the future version.

- **Type:** Function
- **In Version:** v0.3.0 \~ v1.7.X

Set output.

- ```ps1
  # Parameter Set: Single (Default)
  Set-GitHubActionsOutput
    [-Name] <String>
    [-Value] <String>
  ```
- ```ps1
  # Parameter Set: Multiple
  Set-GitHubActionsOutput
    [-InputObject] <Hashtable / OrderedDictionary / PSCustomObject[]>
  ```

## Parameter

### `InputObject`

`<Hashtable / OrderedDictionary / PSCustomObject[]>` Outputs.

- **Parameter Set:** Multiple
- **Position:** 0
- **Accept Pipeline Input:** True ✔️
- **Accept Pipeline Input By Property Name:** False ❌
- **Alias:**
  - `Input`
  - `Object`

### `Name`

`<String>` Name of the output.

- **Parameter Set:** Single
- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔️
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Key`

### `Value`

`<String>` Value of the output.

- **Parameter Set:** Single
- **Position:** 1
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔️
- **Accept Wildcard Characters:** False ❌

## Output

`<Void>`
