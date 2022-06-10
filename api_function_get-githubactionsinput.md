## `Get-GitHubActionsInput`

- **Type:** Function
- **In Version:** >= v0.3.0
- **Alias:**
  - `Get-GHActionsInput`

### Description

```ps1
# Parameter Set: all
Get-GitHubActionsInput -All [-Trim]

# Parameter Set: one (Default)
Get-GitHubActionsInput [-Name] <String> [-Require] [-RequireFailMessage <String>] [-Trim]

# Parameter Set: prefix
Get-GitHubActionsInput -NamePrefix <String> [-Trim]

# Parameter Set: suffix
Get-GitHubActionsInput -NameSuffix <String> [-Trim]
```

Get input.

### Parameter

#### `All`

`<Switch>` Get all of the inputs.

- **Parameter Set:** all
- **Position:** Named

#### `Name`

`<String>` Name of the input.

- **Parameter Set:** one
- **Position:** 0
- **Accept Pipeline Input:** True ✔
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Key`

#### `NamePrefix`

`<String>` Name of the inputs start with.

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

`<String>` Name of the inputs end with.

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

#### `Require`

**\[Optional\]** `<Switch>` Whether the input is require; If required and not present, will throw an error.

- **Parameter Set:** one
- **Position:** Named
- **Alias:**
  - `Force`
  - `Forced`
  - `Required`

#### `RequireFailMessage`

**(>= v0.4.1) \[Optional\]** `<String>` The error message when the input is required and not present; Placeholder `{0}` will represent current input name; Default message:

```ps1
'Input `{0}` is not defined!'
#=> Input `foo_bar` is not defined!
```

- **Parameter Set:** one
- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `ErrorMessage`
  - `FailMessage`
  - `RequireErrorMessage`

#### `Trim`

**\[Optional\]** `<Switch>` Trim the input's value.

- **Parameter Set:** one / all / prefix / suffix
- **Position:** Named

### Output

- **all:** `<Hashtable>`
- **one:** `<String>`
- **prefix:** `<Hashtable>`
- **suffix:** `<Hashtable>`
