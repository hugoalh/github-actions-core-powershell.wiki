## Getting Started

- GitHub Actions Runner >= v2.303.0
  - PowerShell >= v7.2.0
  - NodeJS >= v14.15.0 (only for NodeJS wrapper API)

```ps1
Install-Module -Name 'hugoalh.GitHubActionsToolkit' -AcceptLicense
```

```ps1
<# Either #>
Import-Module -Name 'hugoalh.GitHubActionsToolkit' -Scope 'Local'# Recommend
Import-Module -Name 'hugoalh.GitHubActionsToolkit' -Prefix 'GitHubActions' -Scope 'Local'# Changeable Prefix
```
