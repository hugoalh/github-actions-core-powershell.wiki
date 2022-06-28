## `Get-GitHubActionsOpenIdConnectToken`

> **🧪 Experimental:** This is in testing, maybe available in the latest version and/or future version.

- **Type:** Function
- **In Version:** >= v0.4.0
- **Alias:**
  - **(v0.3.X \~ v0.4.X)** `Get-GHActionsOidcToken`
  - **(>= v0.5.0)** `Get-GitHubActionsOidcToken`

### Description

```ps1
Get-GitHubActionsOpenIdConnectToken [[-Audience] <String>]
```

Interact with the GitHub OpenID Connect (OIDC) provider and get a JSON Web Token (JWT) ID token which would help to get access token from third party cloud providers.

### Parameter

#### `Audience`

**\[Optional\]** `<String>` Audience.

- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌

### Output

`<String>` A JSON Web Token (JWT) ID token.
