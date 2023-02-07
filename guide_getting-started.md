## Getting Started

### Install

- PowerShell >= v7.2.0
- NodeJS >= v14.15.0 (only for NodeJS wrapper API)
- NPM >= v6.14.8 (only for NodeJS wrapper API, < v1.2.0)

```ps1
Install-Module -Name 'hugoalh.GitHubActionsToolkit' -AcceptLicense
```

### Use

```ps1
<# Either #>
Import-Module -Name 'hugoalh.GitHubActionsToolkit' -Scope 'Local'# Recommend
Import-Module -Name 'hugoalh.GitHubActionsToolkit' -Prefix 'GitHubActions' -Scope 'Local'# Changeable Prefix
```
