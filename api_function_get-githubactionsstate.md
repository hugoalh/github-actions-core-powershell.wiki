## `Get-GitHubActionsState`

- **Type:** Function
- **In Version:** >= v0.3.0
- **Alias:**
  - `Get-GHActionsState`
  - `Restore-GHActionsState`
  - `Restore-GitHubActionsState`

### Description

```ps1
# Parameter Set: all
Get-GitHubActionsState -All [-Trim]

# Parameter Set: one (Default)
Get-GitHubActionsState [-Name] <String> [-Trim]

# Parameter Set: prefix
Get-GitHubActionsState -NamePrefix <String> [-Trim]

# Parameter Set: suffix
Get-GitHubActionsState -NameSuffix <String> [-Trim]
```

Get state.

### Parameter

#### `All`

`<Switch>` Get all of the states.

- **Parameter Set:** all
- **Position:** Named

#### `Name`

`<String>` Name of the state.

> **⚠ Important:** When this value contains wildcard characters, will throw an error!

- **Parameter Set:** one
- **Position:** 0
- **Accept Pipeline Input:** True ✔
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Key`

#### `NamePrefix`

`<String>` Name of the states start with.

> **⚠ Important:** When this value contains wildcard characters, will throw an error!

- **Parameter Set:** prefix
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

- **Parameter Set:** suffix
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

#### `Trim`

**\[Optional\]** `<Switch>` Trim the state's value.

- **Parameter Set:** one / all / prefix / suffix
- **Position:** Named

### Output

- **all:** `<Hashtable>`
- **one:** `<String>`
- **prefix:** `<Hashtable>`
- **suffix:** `<Hashtable>`
