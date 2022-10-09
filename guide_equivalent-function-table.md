## Equivalent Function Table

|  | **NodeJS Toolkit ([`actions/toolkit`](https://github.com/actions/toolkit))** | **Command (Echo)** | **Environment File** | **Environment Variable** |
|:-:|:-:|:-:|:-:|:-:|
| **`Add-PATH`** | `core.addPath` | ~~`add-path`~~ | `GITHUB_PATH` |  |
| **`Add-ProblemMatcher`** |  | `add-matcher` |  |  |
| **`Add-SecretMask`** | `core.setSecret` | `add-mask` |  |  |
| **`Add-StepSummary`** |  |  | `GITHUB_STEP_SUMMARY` |  |
| **`Add-StepSummaryHeader`** |  |  | `GITHUB_STEP_SUMMARY` |  |
| **`Add-StepSummaryImage`** |  |  | `GITHUB_STEP_SUMMARY` |  |
| **`Add-StepSummaryLink`** |  |  | `GITHUB_STEP_SUMMARY` |  |
| **`Add-StepSummarySubscriptText`** |  |  | `GITHUB_STEP_SUMMARY` |  |
| **`Add-StepSummarySuperscriptText`** |  |  | `GITHUB_STEP_SUMMARY` |  |
| **`Disable-EchoingCommands`** | `core.setCommandEcho` | `echo` |  |  |
| **`Disable-ProcessingCommands`** |  | `stop-commands` |  |  |
| **`Enable-EchoingCommands`** | `core.setCommandEcho` | `echo` |  |  |
| **`Enable-ProcessingCommands`** |  | `{endtoken}` |  |  |
| **`Enter-LogGroup`** | `core.startGroup` | `group` |  |  |
| **`Exit-LogGroup`** | `core.endGroup` | `endgroup` |  |  |
| **`Expand-ToolCacheCompressedFile`** | `toolCache.extract7z` / `toolCache.extractTar` / `toolCache.extractXar` / `toolCache.extractZip` |  |  |  |
| **`Export-Artifact`** | `artifact.artifactClient.uploadArtifact` |  |  |  |
| **`Find-ToolCache`** | `toolCache.find` / `toolCache.findAllVersions` |  |  |  |
| **`Get-Input`** | `core.getInput` |  |  | `INPUT_{NAME}` |
| **`Get-IsDebug`** | `core.isDebug` |  |  | `RUNNER_DEBUG` |
| **`Get-OpenIdConnectToken`** | `core.getIDToken` |  |  |  |
| **`Get-State`** | `core.getState` |  |  | `STATE_{NAME}` |
| **`Get-StepSummary`** |  |  | `GITHUB_STEP_SUMMARY` |  |
| **`Get-WebhookEventPayload`** | `github.context.payload` |  |  |  |
| **`Get-WorkflowRunUri`** |  |  |  |  |
| **`Import-Artifact`** | `artifact.artifactClient.downloadArtifact` / `artifact.artifactClient.downloadAllArtifacts` |  |  |  |
| **`Invoke-ToolCacheToolDownloader`** | `toolCache.downloadTool` |  |  |  |
| **`Register-ToolCacheDirectory`** | `toolCache.cacheDir` |  |  |  |
| **`Register-ToolCacheFile`** | `toolCache.cacheFile` |  |  |  |
| **`Remove-ProblemMatcher`** |  | `remove-matcher` |  |  |
| **`Remove-StepSummary`** |  |  | `GITHUB_STEP_SUMMARY` |  |
| **`Restore-Cache`** | `cache.restoreCache` |  |  |  |
| **`Save-Cache`** | `cache.saveCache` |  |  |  |
| **`Set-EnvironmentVariable`** | `core.exportVariable` | ~~`set-env`~~ | `GITHUB_ENV` |  |
| **`Set-Output`** | `core.setOutput` | `set-output` | `GITHUB_OUTPUT` |  |
| **`Set-State`** | `core.saveState` | `save-state` | `GITHUB_STATE` |  |
| **`Set-StepSummary`** |  |  | `GITHUB_STEP_SUMMARY` |  |
| **`Test-Environment`** |  |  |  |  |
| **`Test-NodeJsEnvironment`** |  |  |  |  |
| **`Write-Annotation`** |  |  |  |  |
| **`Write-Command`** |  |  |  |  |
| **`Write-Debug`** | `core.debug` | `debug` |  |  |
| **`Write-Error`** | `core.error` | `error` |  |  |
| **`Write-Fail`** | `core.setFailed` | `error` |  |  |
| **`Write-Notice`** | `core.notice` | `notice` |  |  |
| **`Write-Raw`** | `core.group` |  |  |  |
| **`Write-Warning`** | `core.warning` | `warning` |  |  |
