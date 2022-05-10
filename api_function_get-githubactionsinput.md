## `Get-GitHubActionsInput`

- **Type:** Function
- **In Version:** >= v0.3.0
- **Alias:**
  - `Get-GHActionsInput`

### Description

```ps1
# Parameter Set: One (Default)
Get-GitHubActionsInput [-Name] <String> [-Require] [-Trim]

# Parameter Set: All
Get-GitHubActionsInput -All [-Trim]

# Parameter Set: Prefix
Get-GitHubActionsInput -NamePrefix <String> [-Trim]

# Parameter Set: Suffix
Get-GitHubActionsInput -NameSuffix <String> [-Trim]
```

Get input.

### Parameter

#### `Name`

`<String>` Name of the input.

> **⚠ Important:** When this value contains wildcard characters, will throw an error!

- **Parameter Set:** One
- **Position:** 0
- **Accept Pipeline Input:** True ✔
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Key`

#### `Require`

**\[Optional\]** `<Switch>` Whether the input is require; If required and not present, will throw an error.

- **Parameter Set:** One
- **Position:** Named
- **Alias:**
  - `Force`
  - `Forced`
  - `Required`

#### `NamePrefix`

`<String>` Name of the inputs start with.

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

`<String>` Name of the inputs end with.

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

`<Switch>` Get all of the inputs.

- **Parameter Set:** All
- **Position:** Named

#### `Trim`

**\[Optional\]** `<Switch>` Trim the input's value.

- **Parameter Set:** One / All / Prefix / Suffix
- **Position:** Named

### Output

- **One:** `<String>`
- **All:** `<Hashtable>`
- **Prefix:** `<Hashtable>`
- **Suffix:** `<Hashtable>`
