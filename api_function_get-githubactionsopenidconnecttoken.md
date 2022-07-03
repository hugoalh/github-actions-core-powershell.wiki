## `Get-GitHubActionsOpenIdConnectToken`

> **🧪 Experimental:** This is in testing, maybe available in the latest version and/or future version.

- **Type:** Function
- **In Version:** >= v0.4.0
- **Alias:**
  - **(v0.3.X \~ v0.4.X)** `Get-GHActionsOidcToken`
  - **(>= v0.5.0)** `Get-GitHubActionsOidcToken`

### Description

```ps1
Get-GitHubActionsOpenIdConnectToken [[-Audience] <String>] [-UseNodeJsWrapper]
```

Interact with the GitHub OpenID Connect (OIDC) provider and get a JSON Web Token (JWT) ID token which would help to get access token from third party cloud providers.

### Parameter

#### `Audience`

**\[Optional\]** `<String>` Audience.

- **Position:** 0
- **Accept Pipeline Input:**
  - **(>= v0.5.0)** True ✔
  - **(v0.4.X)** False ❌
- **Accept Pipeline Input By Property Name:**
  - **(>= v0.5.0)** True ✔
  - **(v0.4.X)** False ❌
- **Accept Wildcard Characters:** False ❌

#### `UseNodeJsWrapper`

**(>= v0.5.0) \[Optional\]** `<Switch>` Use NodeJS wrapper edition instead of PowerShell edition.

- **Position:** Named
- **Accept Pipeline Input By Property Name:** True ✔
- **Alias:**
  - `NodeJs`
  - `NodeJsWrapper`
  - `UseNodeJs`

### Output

`<String>` A JSON Web Token (JWT) ID token.
