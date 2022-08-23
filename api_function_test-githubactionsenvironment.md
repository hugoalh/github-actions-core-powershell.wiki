## `Test-GitHubActionsEnvironment`

> **⚠ Important:** Do not confused with function [`Test-GitHubActionsNodeJsEnvironment`](./api_function_test-githubactionsnodejsenvironment#Test-GitHubActionsNodeJsEnvironment)!

- **Type:** Function
- **In Version:** >= v0.3.0

### Description

```ps1
Test-GitHubActionsEnvironment [-Artifact] [-Cache] [-OpenIdConnect] [-StepSummary] [-ToolCache] [-Mandatory] [-MandatoryMessage <String>]
```

Test the current process whether is executing inside the GitHub Actions environment.

### Parameter

#### `Artifact`

**\[Optional\]** `<Switch>` Also test the current process whether has GitHub Actions artifact resources.

- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌

#### `Cache`

**\[Optional\]** `<Switch>` Also test the current process whether has GitHub Actions cache resources.

- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌

#### `Mandatory`

**\[Optional\]** `<Switch>` The requirement whether is mandatory; If mandatory but not fulfill, will throw an error.

- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌
- **Alias:**
  - `Require`
  - `Required`

#### `MandatoryMessage`

**\[Optional\]** `<String>` Message when the requirement is mandatory but not fulfill.

- **Default Value:**
  ```ps1
  'This process require to execute inside the GitHub Actions environment!'
  ```
- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** False ❌
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `RequiredMessage`
  - `RequireMessage`

#### `OpenIdConnect`

**\[Optional\]** `<Switch>` Also test the current process whether has GitHub Actions OpenID Connect (OIDC) resources.

- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌
- **Alias:**
  - `Oidc`

#### `StepSummary`

**\[Optional\]** `<Switch>` Also test the current process whether has GitHub Actions step summary resources.

- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌

#### `ToolCache`

**\[Optional\]** `<Switch>` Also test the current process whether has GitHub Actions tool cache resources.

- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌

### Output

`<Boolean>` Test result.
