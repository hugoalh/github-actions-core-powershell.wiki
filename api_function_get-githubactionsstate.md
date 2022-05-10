## `Get-GitHubActionsState`

- **Type:** Function
- **In Version:** >= v0.3.0
- **Alias:**
  - `Get-GHActionsState`
  - `Restore-GHActionsState`
  - `Restore-GitHubActionsState`

### Description

```ps1
# Parameter Set: One (Default)
Get-GitHubActionsState [-Name] <String> [-Trim]

# Parameter Set: All
Get-GitHubActionsState -All [-Trim]

# Parameter Set: Prefix
Get-GitHubActionsState -NamePrefix <String> [-Trim]

# Parameter Set: Suffix
Get-GitHubActionsState -NameSuffix <String> [-Trim]
```

Get state.

### Parameter

#### `Name`

`<String>` Name of the state.

> **⚠ Important:** When this value contains wildcard characters, will throw an error!

- **Parameter Set:** One
- **Position:** 0
- **Accept Pipeline Input:** True ✔
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Key`

#### `NamePrefix`

`<String>` Name of the states start with.

> **⚠ Important:** When this value contains wildcard characters, will throw an error!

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

#### `NameSuffix`

`<String>` Name of the states end with.

> **⚠ Important:** When this value contains wildcard characters, will throw an error!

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

#### `All`

`<Switch>` Get all of the states.

- **Parameter Set:** All
- **Position:** Named

#### `Trim`

**\[Optional\]** `<Switch>` Trim the state's value.

- **Parameter Set:** One / All / Prefix / Suffix
- **Position:** Named

### Output

- **One:** `<String>`
- **All:** `<Hashtable>`
- **Prefix:** `<Hashtable>`
- **Suffix:** `<Hashtable>`
