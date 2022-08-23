## `Add-GitHubActionsSecretMask`

- **Type:** Function
- **In Version:** >= v0.3.0
- **Alias:**
  - `Add-GitHubActionsMask`
  - `Add-GitHubActionsSecret`

### Description

```ps1
Add-GitHubActionsSecretMask [-Value] <String> [-WithChunks]
```

Make a secret will get masked from the log.

### Parameter

#### `Value`

`<String>` The secret.

- **Position:** 0
- **Accept Pipeline Input:** True ✔
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Key`
  - `Secret`
  - `Token`

#### `WithChunks`

**\[Optional\]** `<Switch>` Split the secret to chunks to well make a secret will get masked from the log.

- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌
- **Alias:**
  - `Chunk`
  - `Chunks`
  - `WithChunk`

### Output

`<Void>`
