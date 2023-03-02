## `Invoke-GitHubActionsToolCacheToolDownloader`

> **🔘 NodeJS Wrapper:** This dependents and requires NodeJS to invoke.

- **Type:** Function
- **In Version:** >= v0.5.0

### Description

```ps1
Invoke-ToolCacheToolDownloader [-Uri] <Uri> [-Destination <String>] [-Authorization <String>] [-Header <Hashtable>]
```

Download a tool from URI and stream it into a file.

### Parameter

#### `Authorization`

**\[Optional\]** `<String>` Authorization of the URI request.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Auth`

#### `Destination`

**\[Optional\]** `<String>` Path for the tool destination.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Target`

#### `Header`

**\[Optional\]** `<Hashtable>` Header of the URI request.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Headers`

#### `Uri`

`<Uri>` URI of the tool.

- **Position:** 0
- **Accept Pipeline Input:** True ✔
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - **(>= v1.1.0)** `Source`
  - `Url`

### Output

`<String>` Absolute path of the downloaded tool.
