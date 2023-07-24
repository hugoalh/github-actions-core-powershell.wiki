# `Write-GitHubActionsDebug`

- **Type:** Function
- **In Version:** >= v0.3.0

## Description

```ps1
Write-GitHubActionsDebug
  [-Message] <String>
  [-SkipEmptyLine]
  [-PassThru]
```

Prints a debug message to the log.

## Parameter

### `Message`

`<String>` Message that need to log at debug level.

- **Position:** 0
- **Accept Pipeline Input:** True ✔️
- **Accept Pipeline Input By Property Name:** True ✔️
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Content`

### `PassThru`

**(>= v1.6.0) \[Optional\]** `<Switch>` Return the message. By default, this function does not generate any output.

- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌

### `SkipEmptyLine`

**(>= v1.6.0) \[Optional\]** `<Switch>` Whether to skip empty line.

- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌
- **Alias:**
  - `NoEmptyLine`

## Output

- `<String>` When use the parameter `PassThru`, this function return the message.
- `<Void>` By default, this function does not generate any output.
