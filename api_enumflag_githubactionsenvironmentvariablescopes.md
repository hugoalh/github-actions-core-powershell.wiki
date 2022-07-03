## `GitHubActionsEnvironmentVariableScopes`

- **Type:** Enum Flag
- **In Version:** >= v0.5.0

### Description

```ps1
[Flags()] Enum GitHubActionsEnvironmentVariableScopes {
  Current = 1
  Subsequent = 2
}
```

GitHub Actions environment variable scopes.

### Example

```ps1
[GitHubActionsEnvironmentVariableScopes]3
#=> Current, Subsequent
```
