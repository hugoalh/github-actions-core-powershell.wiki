## `Test-GitHubActionsEnvironment`

- **Type:** Function
- **In Version:** >= v0.3.0
- **Alias:**
  - **(v0.3.X \~ v0.4.X)** `Test-GHActionsEnvironment`

### Description

```ps1
Test-GitHubActionsEnvironment [-Artifact] [-Cache] [-OpenIdConnect] [-StepSummary] [-ToolCache] [-Mandatory] [-MandatoryMessage <String>]
```

Test the current process whether is executing inside the GitHub Actions environment.

### Parameter

#### `Artifact`

**(>= v0.5.0) \[Optional\]** `<Switch>` Also test the current process whether has GitHub Actions artifact resources.

- **Position:** Named

#### `Cache`

**(>= v0.5.0) \[Optional\]** `<Switch>` Also test the current process whether has GitHub Actions cache resources.

- **Position:** Named

#### `Mandatory`

**(>= v0.5.0) \[Optional\]** `<Switch>` The requirement whether is mandatory; If mandatory but not fulfill, will throw an error.

- **Position:** Named
- **Alias:**
  - `Force`
  - `Forced`
  - `Require`
  - `Required`

#### `MandatoryMessage`

**(>= v0.5.0) \[Optional\]** `<String>` Message when the requirement is mandatory but not fulfill.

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

**(>= v0.5.0) \[Optional\]** `<Switch>` Also test the current process whether has GitHub Actions OpenID Connect (OIDC) resources.

- **Position:** Named
- **Alias:**
  - `Oidc`

#### `StepSummary`

**(>= v0.5.0) \[Optional\]** `<Switch>` Also test the current process whether has GitHub Actions step summary resources.

- **Position:** Named

#### `ToolCache`

**(>= v0.5.0) \[Optional\]** `<Switch>` Also test the current process whether has GitHub Actions tool cache resources.

- **Position:** Named

#### `Require`

> **❌ Removed:** This is officially removed, will throw error in the latest version.

**(v0.3.X \~ v0.4.X) \[Optional\]** `<Switch>` Whether the requirement is require; If required and not fulfill, will throw an error.

- **Position:** Named
- **Alias:**
  - `Force`
  - `Forced`
  - `Required`

### Output

`<Boolean>` Test result.
