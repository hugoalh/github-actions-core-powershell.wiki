## `Get-GitHubActionsInput`

- **Type:** Function
- **In Version:** >= v0.3.0
- **Alias:**
  - **(v0.3.X \~ v0.4.X)** `Get-GHActionsInput`

### Description

```ps1
# Parameter Set: All
Get-GitHubActionsInput -All [-EmptyStringAsNull] [-Trim]

# Parameter Set: One (Default)
Get-GitHubActionsInput [-Name] <String> [-Mandatory] [-MandatoryMessage <String>] [-EmptyStringAsNull] [-Trim]

# Parameter Set: Prefix
Get-GitHubActionsInput -NamePrefix <String> [-EmptyStringAsNull] [-Trim]

# Parameter Set: Suffix
Get-GitHubActionsInput -NameSuffix <String> [-EmptyStringAsNull] [-Trim]
```

Get input.

### Parameter

#### `All`

`<Switch>` Get all of the inputs.

- **Parameter Set:** All
- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌

#### `EmptyStringAsNull`

**(>= v0.5.0) \[Optional\]** `<Switch>` Assume empty string of input's value as `$Null`.

- **Parameter Set:**
  - All
  - One
  - Prefix
  - Suffix
- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌

#### `Mandatory`

**\[Optional\]** `<Switch>` The input whether is mandatory; If mandatory but not exist, will throw an error.

- **Parameter Set:** One
- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌
- **Alias:**
  - **(v0.3.X \~ v0.4.X)** `Force`
  - **(v0.3.X \~ v0.4.X)** `Forced`
  - `Require`
  - `Required`

> **⚠ Important:** Word "Mandatory" is added since v0.5.0, previously word "Require" is used.

#### `MandatoryMessage`

**(>= v0.5.0) \[Optional\]** `<String>` Message when the input is mandatory but not exist; Placeholder `{0}` will represent current input name.

- **Parameter Set:** One
- **Default Value:**
  ```ps1
  'Input `{0}` is not defined!'
  #=> Input `foo_bar` is not defined!
  ```
- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `RequiredMessage`
  - `RequireMessage`

#### `Name`

`<String>` Name of the input.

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

`<String>` Name of the inputs start with.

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

**\[Optional\]** `<Switch>` Trim the input's value.

- **Parameter Set:**
  - All
  - One
  - Prefix
  - Suffix
- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌

#### `RequireFailMessage`

> **❌ Removed:** This is officially removed, will throw error in the latest version.

**(v0.4.1) \[Optional\]** `<String>` The error message when the input is required and not present; Placeholder `{0}` will represent current input name; Default message:

```ps1
'Input `{0}` is not defined!'
#=> Input `foo_bar` is not defined!
```

- **Parameter Set:** One
- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `ErrorMessage`
  - `FailMessage`
  - `RequireErrorMessage`

### Output

- **All:** `<Hashtable>` Inputs.
- **One:** `<String>` Input value.
- **Prefix:** `<Hashtable>` Inputs.
- **Suffix:** `<Hashtable>` Inputs.
