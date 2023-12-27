# `Write-GitHubActionsStdOutCommand`

- **Type:** Function
- **In Version:** >= v1.4.0
- **Alias:**
  - `Write-GitHubActionsCommand`

Write stdout command to communicate with the runner machine.

> **🅰️ Advanced**
>
> This function is suitable for advanced users, useful when GitHub Actions has new stdout commands but this module has not include yet.

- ```ps1
  Write-GitHubActionsStdOutCommand
    [-StdOutCommand] <String>
    [[-Parameter] <Hashtable>]
    [[-Value] <String>]
  ```
- ```ps1
  # >= v2.0.0
  Write-GitHubActionsStdOutCommand
    [-StdOutCommand] <String>
    [[-Parameter] <PSCustomObject>]
    [[-Value] <String>]
  ```
- ```ps1
  # >= v2.0.0
  Write-GitHubActionsStdOutCommand
    [-StdOutCommand] <String>
    [[-Parameter] <OrderedDictionary>]
    [[-Value] <String>]
  ```

## Parameter

### `StdOutCommand`

`<String>` Stdout command.

- **Position:** 0
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔️
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Command`

### `Parameter`

- **(>= v2.0.0) \[Optional\]** `<Hashtable | PSCustomObject | OrderedDictionary>` Parameters of the stdout command.
- **(< v2.0.0) \[Optional\]** `<Hashtable>` Parameters of the stdout command.

•

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔️
- **Alias:**
  - `Parameters`
  - `Properties`
  - `Property`

### `Value`

**\[Optional\]** `<String>` Value of the stdout command.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔️
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Content`
  - `Message`

## Output

`<Void>`
