# `Test-GitHubActionsEnvironment`

- **Type:** Function
- **In Version:** >= v0.3.0

Test the current process whether is executing inside the GitHub Actions environment.

- ```ps1
  # >= v2.0.0; Parameter Set: Mandatory
  Test-GitHubActionsEnvironment
    [-Artifact]
    [-Cache]
    [-OpenIdConnect]
    [-ToolCache]
    -Mandatory
    [-MandatoryMessage <String>]
  ```
- ```ps1
  # >= v2.0.0; Parameter Set: Optional (Default)
  Test-GitHubActionsEnvironment
    [-Artifact]
    [-Cache]
    [-OpenIdConnect]
    [-ToolCache]
  ```
- ```ps1
  # < v2.0.0
  Test-GitHubActionsEnvironment
    [-Artifact]
    [-Cache]
    [-OpenIdConnect]
    [-ToolCache]
    [-Mandatory]
    [-MandatoryMessage <String>]
  ```

## Parameter

### `Artifact`

**\[Optional\]** `<Switch>` Also test whether have artifact resources.

- **Parameter Set: (>= v2.0.0)**
  - Optional
  - Mandatory
- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌

### `Cache`

**\[Optional\]** `<Switch>` Also test whether have cache resources.

- **Parameter Set: (>= v2.0.0)**
  - Optional
  - Mandatory
- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌

### `Mandatory`

- **(>= v2.0.0)** `<Switch>` Whether the requirement is mandatory; If mandatory but not fulfill, will throw an error (PowerShell error).
- **(< v2.0.0) \[Optional\]** `<Switch>` Whether the requirement is mandatory; If mandatory but not fulfill, will throw an error (PowerShell error).

•

- **Parameter Set: (>= v2.0.0)** Mandatory
- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌
- **Alias:**
  - `Require`
  - `Required`

### `MandatoryMessage`

**\[Optional\]** `<String>` Message when the requirement is mandatory but not fulfill.

- **Parameter Set: (>= v2.0.0)** Mandatory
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

### `OpenIdConnect`

**\[Optional\]** `<Switch>` Also test whether have OpenID Connect (OIDC) resources.

- **Parameter Set: (>= v2.0.0)**
  - Optional
  - Mandatory
- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌
- **Alias:**
  - `Oidc`

### `ToolCache`

**\[Optional\]** `<Switch>` Also test whether have tool cache resources.

- **Parameter Set: (>= v2.0.0)**
  - Optional
  - Mandatory
- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌

## Output

- `<Boolean>` Test result when the requirement is not mandatory.
- `<Void>` Nothing when the requirement is mandatory.
