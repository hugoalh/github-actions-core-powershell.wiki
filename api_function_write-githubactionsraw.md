## `Write-GitHubActionsRaw`

- **Type:** Function
- **In Version:** >= v0.5.0

### Description

```ps1
Write-GitHubActionsRaw [-InputObject] <Any> [-GroupTitle <String>]
```

Print anything to the log without accidentally execute any commands.

### Parameter

#### `GroupTitle`

**\[Optional\]** `<String>` Title of the log group; This creates an expandable group in the log, and anything are inside this expandable group in the log.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `GroupHeader`
  - `Header`
  - `Title`

#### `InputObject`

`<Any>` Item that need to log.

- **Position:** 0
- **Accept Pipeline Input:** True ✔
- **Accept Pipeline Input By Property Name:**
  - **(>= v1.1.0)** True ✔
  - **(< v1.1.0)** False ❌
- **Alias:**
  - `Content`
  - `Input`
  - `Message`
  - `Object`

### Output

`<Void>`
