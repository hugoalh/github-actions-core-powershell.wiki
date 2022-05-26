## `Get-GitHubActionsOidcToken`

> **🧪 Experimental:** This is in testing, maybe available in the latest version and/or future version.

- **Type:** Function
- **In Version:** >= v0.4.0
- **Alias:**
  - `Get-GHActionsOidcToken`

### Description

```ps1
Get-GitHubActionsOidcToken [[-Audience] <String>]
```

Interact with the GitHub OIDC provider and get a JWT ID token which would help to get access token from third party cloud providers.

### Parameter

#### `Audience`

**\[Optional\]** `<String>` Audience.

- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌

### Output

`<String>` JWT ID token.
