# `Add-GitHubActionsSecretMask`

- **Type:** Function
- **In Version:** >= v0.3.0
- **Alias:**
  - `Add-GitHubActionsMask`
  - `Add-GitHubActionsSecret`

Make a secret get masked from the log.

- ```ps1
  Add-GitHubActionsSecretMask
    [-Value] <String>
  ```

## Parameter

### `Value`

`<String>` A secret that need to get masked from the log.

- **Position:** 0
- **Accept Pipeline Input:** True ✔️
- **Accept Pipeline Input By Property Name:** True ✔️
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Key`
  - `Secret`
  - `Token`

### `WithChunks`

> **👎 Deprecated**
>
> This is officially deprecated, maybe throw warning in the latest version, and maybe remove in the future version.

**(< v2.0.0) \[Optional\]** `<Switch>` Whether to split a secret into chunks to well make a secret get masked from the log.

- **Position:** Named
- **Accept Pipeline Input By Property Name:** True ✔️
- **Alias:**
  - `Advance`
  - `Advanced`
  - `Chunk`
  - `Chunks`
  - `WithChunk`

## Output

`<Void>`
