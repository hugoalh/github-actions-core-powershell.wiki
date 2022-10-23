## `GitHubActionsFileCommandTypes`

- **Type:** Enum Flag
- **In Version:** >= v1.1.0

### Description

GitHub Actions file command types.

| **Name** | **Hashcode** |
|:-:|:-:|
| `EnvironmentVariable` | 1 |
| `Output` | 2 |
| `Path` | 4 |
| `State` | 8 |
| `StepSummary` | 16 |

### Example

```ps1
[GitHubActionsFileCommandTypes]3
#=> EnvironmentVariable, Output
```
