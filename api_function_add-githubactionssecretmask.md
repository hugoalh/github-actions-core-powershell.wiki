## `Add-GitHubActionsSecretMask`

- **Type:** Function
- **In Version:** >= v0.3.0
- **Alias:**
  - **(v0.3.X \~ v0.4.X)** `Add-GHActionsMask`
  - **(v0.3.X \~ v0.4.X)** `Add-GHActionsSecret`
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
  - **(>= v0.5.0)** `Chunk`
  - **(>= v0.5.0)** `Chunks`
  - `WithChunk`

### Output

`<Void>`
