## `Get-GitHubActionsState`

- **Type:** Function
- **In Version:** >= v0.3.0
- **Alias:**
  - **(v0.3.X \~ v0.4.X)** `Get-GHActionsState`
  - **(v0.3.X \~ v0.4.X)** `Restore-GHActionsState`
  - `Restore-GitHubActionsState`

### Description

```ps1
# Parameter Set: All
Get-GitHubActionsState -All [-EmptyStringAsNull] [-Trim]

# Parameter Set: One (Default)
Get-GitHubActionsState [-Name] <String> [-EmptyStringAsNull] [-Trim]

# Parameter Set: Prefix
Get-GitHubActionsState -NamePrefix <String> [-EmptyStringAsNull] [-Trim]

# Parameter Set: Suffix
Get-GitHubActionsState -NameSuffix <String> [-EmptyStringAsNull] [-Trim]
```

Get state.

### Parameter

#### `All`

`<Switch>` Get all of the states.

- **Parameter Set:** All
- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌

#### `EmptyStringAsNull`

**(>= v0.5.0) \[Optional\]** `<Switch>` Assume empty string of state's value as `$Null`.

- **Parameter Set:**
  - All
  - One
  - Prefix
  - Suffix
- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌

#### `Name`

`<String>` Name of the state.

- **Parameter Set:** One
- **Position:** 0
- **Accept Pipeline Input:**
  - **(>= v0.5.0)** False ❌
  - **(v0.3.X \~ v0.4.X)** True ✔
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Key`

#### `NamePrefix`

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

#### `NameSuffix`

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

#### `Trim`

**\[Optional\]** `<Switch>` Trim the state's value.

- **Parameter Set:**
  - All
  - One
  - Prefix
  - Suffix
- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌

### Output

- **All:** `<Hashtable>` States.
- **One:** `<String>` State value.
- **Prefix:** `<Hashtable>` States.
- **Suffix:** `<Hashtable>` States.
