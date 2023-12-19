# Equivalent Function Table

|  | **NodeJS Toolkit ([`actions/toolkit`](https://github.com/actions/toolkit))** | **Command (Echo)** | **Environment Path / Variable** |
|:-:|:-:|:-:|:-:|
| **`Add-PATH`** | `core.addPath` | ~~`add-path`~~ | `GITHUB_PATH` |
| **`Add-ProblemMatcher`** |  | `add-matcher` |  |
| **`Add-SecretMask`** | `core.setSecret` | `add-mask` |  |
| **`Add-Summary` / ~~`Add-StepSummary`~~** |  |  | `GITHUB_STEP_SUMMARY` |
| **`Add-SummaryHeader` / ~~`Add-StepSummaryHeader`~~** |  |  | `GITHUB_STEP_SUMMARY` |
| **`Add-SummaryImage` / ~~`Add-StepSummaryImage`~~** |  |  | `GITHUB_STEP_SUMMARY` |
| **`Add-SummaryLink` / ~~`Add-StepSummaryLink`~~** |  |  | `GITHUB_STEP_SUMMARY` |
| **`Add-SummarySubscriptText` / ~~`Add-StepSummarySubscriptText`~~** |  |  | `GITHUB_STEP_SUMMARY` |
| **`Add-SummarySuperscriptText` / ~~`Add-StepSummarySuperscriptText`~~** |  |  | `GITHUB_STEP_SUMMARY` |
| **`Disable-StdOutCommandEcho`** | `core.setCommandEcho` | `echo` |  |
| **`Disable-StdOutCommandProcess`** |  | `stop-commands` |  |
| **`Enable-StdOutCommandEcho`** | `core.setCommandEcho` | `echo` |  |
| **`Enable-StdOutCommandProcess`** |  | `{endtoken}` |  |
| **`Enter-LogGroup`** | `core.startGroup` | `group` |  |
| **`Exit-LogGroup`** | `core.endGroup` | `endgroup` |  |
| **`Expand-ToolCacheCompressedFile`** | `toolCache.extract7z` / `toolCache.extractTar` / `toolCache.extractXar` / `toolCache.extractZip` |  |  |
| **`Export-Artifact`** | `artifact.artifactClient.uploadArtifact` |  |  |
| **`Find-ToolCache`** | `toolCache.find` / `toolCache.findAllVersions` |  |  |
| **`Get-Artifact`** | `artifact.artifactClient.getArtifact` |  |  |
| **`Get-Input`** | `core.getInput` |  | `INPUT_{NAME}` |
| **`Get-DebugStatus`** | `core.isDebug` |  | `RUNNER_DEBUG` |
| **`Get-OpenIdConnectToken`** | `core.getIDToken` |  |  |
| **`Get-State`** | `core.getState` |  | `STATE_{NAME}` |
| **`Get-Summary` / ~~`Get-StepSummary`~~** |  |  | `GITHUB_STEP_SUMMARY` |
| **`Get-WebhookEventPayload`** | `github.context.payload` |  |  |
| **`Import-Artifact`** | `artifact.artifactClient.downloadArtifact` / `artifact.artifactClient.downloadAllArtifacts` |  |  |
| **`Invoke-ToolCacheToolDownloader`** | `toolCache.downloadTool` |  |  |
| **`Register-ToolCacheDirectory`** | `toolCache.cacheDir` |  |  |
| **`Register-ToolCacheFile`** | `toolCache.cacheFile` |  |  |
| **`Remove-ProblemMatcher`** |  | `remove-matcher` |  |
| **`Remove-Summary` / ~~`Remove-StepSummary`~~** |  |  | `GITHUB_STEP_SUMMARY` |
| **`Restore-Cache`** | `cache.restoreCache` |  |  |
| **`Save-Cache`** | `cache.saveCache` |  |  |
| **`Set-EnvironmentVariable`** | `core.exportVariable` | ~~`set-env`~~ | `GITHUB_ENV` |
| **`Set-Output`** | `core.setOutput` | ~~`set-output`~~ | `GITHUB_OUTPUT` |
| **`Set-State`** | `core.saveState` | ~~`save-state`~~ | `GITHUB_STATE` |
| **`Set-Summary` / ~~`Set-StepSummary`~~** |  |  | `GITHUB_STEP_SUMMARY` |
| **`Write-Debug`** | `core.debug` | `debug` |  |
| **`Write-Error`** | `core.error` | `error` |  |
| **`Write-Fail`** | `core.setFailed` | `error` |  |
| **`Write-Notice`** | `core.notice` | `notice` |  |
| **~~`Write-Raw`~~** | `core.group` |  |  |
| **`Write-Warning`** | `core.warning` | `warning` |  |
