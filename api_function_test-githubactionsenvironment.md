## `Test-GitHubActionsEnvironment`

> **⚠ Important:** Do not confused with function [`Test-GitHubActionsNodeJsEnvironment`](./api_function_testgithubactionsnodejsenvironment)!

- **Type:** Function
- **In Version:** >= v0.3.0

### Description

```ps1
Test-GitHubActionsEnvironment [-Artifact] [-Cache] [-OpenIdConnect] [-ToolCache] [-Mandatory] [-MandatoryMessage <String>]
```

Test the current process whether is executing inside the GitHub Actions environment.

### Parameter

#### `Artifact`

**\[Optional\]** `<Switch>` Also test whether has artifact resources.

- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌

#### `Cache`

**\[Optional\]** `<Switch>` Also test whether has cache resources.

- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌

#### `Mandatory`

- **(>= v1.4.0) \[Optional\]** `<Switch>` Whether the requirement is mandatory; If mandatory but not fulfill, will throw an PowerShell error annotation.
- **(< v1.4.0) \[Optional\]** `<Switch>` Whether the requirement is mandatory; If mandatory but not fulfill, will throw an GitHub Actions fail annotation.

•

- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌
- **Alias:**
  - `Require`
  - `Required`

#### `MandatoryMessage`

**\[Optional\]** `<String>` Message when the requirement is mandatory but not fulfill.

- **Default Value:**
  ```ps1
  'This process requires to invoke inside the GitHub Actions environment!'
  ```
- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `RequiredMessage`
  - `RequireMessage`

#### `OpenIdConnect`

**\[Optional\]** `<Switch>` Also test whether has OpenID Connect (OIDC) resources.

- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌
- **Alias:**
  - `Oidc`

#### `ToolCache`

**\[Optional\]** `<Switch>` Also test whether has tool cache resources.

- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌

#### `StepSummary`

> **👎 Deprecated:** This is officially deprecated, maybe throw warning in the latest version, and maybe remove in the future version.

**(< v1.4.0) \[Optional\]** `<Switch>` Also test whether has step summary resources.

- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌

### Output

- `<Boolean>` Test result when the requirement is not mandatory.
- `<Void>` Nothing when the requirement is mandatory.
