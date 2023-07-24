# `ConvertFrom-GitHubActionsCsvM`

> **⚠️ Important:** Do not confused with function [`ConvertFrom-GitHubActionsCsvS`](./api_function_convertfromgithubactionscsvs)!

- **Type:** Function
- **In Version:** >= v1.6.0

## Description

```ps1
ConvertFrom-GitHubActionsCsvM
  [-InputObject] <String>
  [-AsHashtable]
```

Convert a CSVM-formatted string to a collection of custom objects or a collection of hashtables.

## Parameter

### `AsHashtable`

**\[Optional\]** `<Switch>` Whether to output as a collection of hashtables instead of a collection of objects.

- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌
- **Alias:**
  - `ToHashtable`

### `InputObject`

`<String>` CSVM string that need to convert from.

- **Position:** 0
- **Accept Pipeline Input:** True ✔️
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Input`
  - `Object`

## Output

- `<Hashtable[]>` Result as hashtable.
- `<PSCustomObject[]>` Result as object.
