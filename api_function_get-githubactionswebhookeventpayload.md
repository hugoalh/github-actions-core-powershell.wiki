## `Get-GitHubActionsWebhookEventPayload`

- **Type:** Function
- **In Version:** >= v0.3.0
- **Alias:**
  - `Get-GHActionsEvent`
  - `Get-GHActionsPayload`
  - `Get-GHActionsWebhookEvent`
  - `Get-GHActionsWebhookEventPayload`
  - `Get-GHActionsWebhookPayload`
  - `Get-GitHubActionsEvent`
  - `Get-GitHubActionsPayload`
  - `Get-GitHubActionsWebhookEvent`
  - `Get-GitHubActionsWebhookPayload`

### Description

```ps1
Get-GitHubActionsWebhookEventPayload [-AsHashtable] [-Depth <Int>] [-NoEnumerate]
```

Get the complete webhook event payload.

### Parameter

#### `AsHashtable`

**\[Optional\]** `<Switch>` Output as hashtable instead of object.

- **Position:** Named
- **Alias:**
  - `ToHashtable`

#### `Depth`

**\[Optional\]** `<Int>` Set the maximum depth the JSON input is allowed to have.

- **Default Value:**
  ```ps1
  1024
  ```
- **Position:** Named

#### `NoEnumerate`

**\[Optional\]** `<Switch>` Specify that output is not enumerated; Setting this parameter causes arrays to be sent as a single object instead of sending every element separately, this guarantees that JSON can be round-tripped via Cmdlet `ConvertTo-Json`.

- **Position:** Named

### Output

- `<Hashtable>` When with parameter `AsHashtable`.
- `<PSCustomObject>` When without parameter `AsHashtable`.
