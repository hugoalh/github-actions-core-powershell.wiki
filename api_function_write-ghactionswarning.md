## `Write-GHActionsWarning`

| **Type** | **In Version** |
|:--|:--|
| Function | >= v0.2.0 |

### Description

```ps1
Write-GHActionsWarning [-Message] <String> [-File <String>] [-Line <UInt32>] [-Column <UInt32>] [-EndLine <UInt32>] [-EndColumn <UInt32>] [-Title <String>] [<CommonParameters>]
```

Prints an warning message to the log.

This is the alias of function [`Write-GHActionsAnnotation`](./api_function_write-ghactionsannotation#Write-GHActionsAnnotation):

```ps1
Write-GHActionsAnnotation [-Type] Warning [-Message] <String> [-File <String>] [-Line <UInt32>] [-Column <UInt32>] [-EndLine <UInt32>] [-EndColumn <UInt32>] [-Title <String>] [<CommonParameters>]
```

### Parameter

#### `Message`

`<string>` Message that need to log at warning level.

> - **Parameter Set:** \*
> - **Position:** 0
> - **Value From Pipeline:** False ❌
> - **Support Wildcard Characters:** False ❌

#### `File`

**\[Optional\]** `<string>` Issue file path.

> - **Parameter Set:** \*
> - **Position:** Named
> - **Value From Pipeline:** False ❌
> - **Support Wildcard Characters:** False ❌

#### `Line`

**\[Optional\]** `<uint32>` Issue file line start.

> - **Parameter Set:** \*
> - **Position:** Named
> - **Value From Pipeline:** False ❌
> - **Support Wildcard Characters:** False ❌

#### `Column`

**\[Optional\]** `<uint32>` Issue file column start.

> - **Parameter Set:** \*
> - **Position:** Named
> - **Value From Pipeline:** False ❌
> - **Support Wildcard Characters:** False ❌

#### `EndLine`

**\[Optional\]** `<uint32>` Issue file line end.

> - **Parameter Set:** \*
> - **Position:** Named
> - **Value From Pipeline:** False ❌
> - **Support Wildcard Characters:** False ❌

#### `EndColumn`

**\[Optional\]** `<uint32>` Issue file column end.

> - **Parameter Set:** \*
> - **Position:** Named
> - **Value From Pipeline:** False ❌
> - **Support Wildcard Characters:** False ❌

#### `Title`

**\[Optional\]** `<string>` Issue title.

> - **Parameter Set:** \*
> - **Position:** Named
> - **Value From Pipeline:** False ❌
> - **Support Wildcard Characters:** False ❌

### Output

`<void>`
