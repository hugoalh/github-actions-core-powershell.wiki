# `Get-GitHubActionsState`

- **Type:** Function
- **In Version:** >= v0.3.0
- **Alias:**
  - `Restore-GitHubActionsState`

Get state.

- ```ps1
  # Parameter Set: One (Default)
  Get-GitHubActionsState
    [-Name] <String>
    [-Trim]
  ```
- ```ps1
  # Parameter Set: All
  Get-GitHubActionsState
    -All
    [-Trim]
  ```
- ```ps1
  # Parameter Set: Prefix
  Get-GitHubActionsState
    -NamePrefix <String>
    [-Trim]
  ```
- ```ps1
  # Parameter Set: Suffix
  Get-GitHubActionsState
    -NameSuffix <String>
    [-Trim]
  ```

## Parameter

### `All`

`<Switch>` Whether to get all of the states.

- **Parameter Set:** All
- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌

### `Name`

`<String>` Name of the state.

- **Parameter Set:** One
- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Key`

### `NamePrefix`

`<String>` Name of the states start with.

- **Parameter Set:** Prefix
- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `KeyPrefix`
  - `KeyStartWith`
  - `NameStartWith`
  - `Prefix`
  - `PrefixKey`
  - `PrefixName`
  - `StartWith`
  - `StartWithKey`
  - `StartWithName`

### `NameSuffix`

`<String>` Name of the states end with.

- **Parameter Set:** Suffix
- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `EndWith`
  - `EndWithKey`
  - `EndWithName`
  - `KeyEndWith`
  - `KeySuffix`
  - `NameEndWith`
  - `Suffix`
  - `SuffixKey`
  - `SuffixName`

### `Trim`

**\[Optional\]** `<Switch>` Whether to trim the value of the state(s).

- **Parameter Set:**
  - All
  - One
  - Prefix
  - Suffix
- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌

### `EmptyStringAsNull`

> **👎 Deprecated**
>
> This is officially deprecated, maybe throw warning in the latest version, and maybe remove in the future version.

**(< v2.0.0) \[Optional\]** `<Switch>` Whether to assume empty string value of the state(s) as `$Null`.

- **Parameter Set:**
  - All
  - One
  - Prefix
  - Suffix
- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌

## Output

- **All:** `<Hashtable>` States.
- **One:** `<String>` Value of the state.
- **Prefix:** `<Hashtable>` States.
- **Suffix:** `<Hashtable>` States.
