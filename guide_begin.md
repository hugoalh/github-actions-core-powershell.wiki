# Begin

## PowerShell

- **Target Version:**
  - **(>= v2.X.X)** >= v7.2.0, &:
    - GitHub Actions Runner >= v2.310.0
    - NodeJS >= v16.13.0 *\[Optional, for NodeJS based wrapper API\]*
  - **(v1.4.X \~ v1.7.X)** >= v7.2.0, &:
    - GitHub Actions Runner >= v2.303.0
    - NodeJS >= v14.15.0 *\[Optional, for NodeJS based wrapper API\]*
- **Domain/Registry:**
  - [PowerShell Gallery](https://www.powershellgallery.com/packages/hugoalh.GitHubActionsToolkit)
    ```ps1
    Install-Module -Name 'hugoalh.GitHubActionsToolkit' -AcceptLicense
    ```
    ```ps1
    Import-Module -Name 'hugoalh.GitHubActionsToolkit' -Scope 'Local'
    ```
