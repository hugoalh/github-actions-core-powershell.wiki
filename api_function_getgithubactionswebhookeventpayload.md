# `Get-GitHubActionsWebhookEventPayload`

- **Type:** Function
- **In Version:** >= v0.3.0
- **Alias:**
  - `Get-GitHubActionsEvent`
  - **(>= v1.6.0)** `Get-GitHubActionsEventPayload`
  - `Get-GitHubActionsPayload`
  - `Get-GitHubActionsWebhookEvent`
  - `Get-GitHubActionsWebhookPayload`

## Description

```ps1
Get-GitHubActionsWebhookEventPayload
  [-AsHashtable]
```

Get the complete webhook event payload.

## Parameter

### `AsHashtable`

**\[Optional\]** `<Switch>` Whether to output as hashtable instead of object.

- **Position:** Named
- **Accept Pipeline Input By Property Name:** False ❌
- **Alias:**
  - `ToHashtable`

## Output

- `<Hashtable>` Webhook event payload as hashtable.
- `<PSCustomObject>` Webhook event payload as object.
