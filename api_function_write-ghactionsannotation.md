## `Write-GHActionsAnnotation`

| **Type** | **In Version** |
|:--|:--|
| Function | >= v0.2.0 |

### Description

```ps1
Write-GHActionsAnnotation [-Type] {Notice | Warning | Warn | Error} [-Message] <String> [-File <String>] [-Line <UInt32>] [-Column <UInt32>] [-EndLine <UInt32>] [-EndColumn <UInt32>] [-Title <String>] [<CommonParameters>]
```

Prints an annotation message to the log.

### Parameter

#### `Type`

`<enum.standard>` Annotation type.

| **String** | **UInt32** |
|:-:|:-:|
| `Notice` | `0` |
| `Warning` / `Warn` | `1` |
| `Error` | `2` |

> - **Parameter Set:** \*
> - **Position:** 0
> - **Value From Pipeline:** False ❌
> - **Support Wildcard Characters:** False ❌

#### `Message`

`<string>` Message that need to log at annotation.

> - **Parameter Set:** \*
> - **Position:** 1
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
