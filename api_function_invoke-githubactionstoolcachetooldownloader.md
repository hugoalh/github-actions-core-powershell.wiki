## `Invoke-GitHubActionsToolCacheToolDownloader`

> **🧪 Experimental:** This is in testing, maybe available in the latest version and/or future version.

> **🔘 NodeJS Wrapper:** This dependents and requires NodeJS to execute.

- **Type:** Function
- **In Version:** >= v0.5.0

### Description

```ps1
Invoke-ToolCacheToolDownloader [-Uri] <Uri> [-Destination <String>] [-Authorization <String>] [-Header <Hashtable>]
```

Download a tool from URI and stream it into a file.

### Parameter

#### `Authorization`

**\[Optional\]** `<String>` Tool URI request authorization.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Auth`

#### `Destination`

**\[Optional\]** `<String>` Tool destination path.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Target`

#### `Header`

**\[Optional\]** `<Hashtable>` Tool URI request header.

- **Position:** Named
- **Accept Pipeline Input:** False ❌
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Headers`

#### `Uri`

`<Uri>` Tool URI.

- **Position:** 0
- **Accept Pipeline Input:** True ✔
- **Accept Pipeline Input By Property Name:** True ✔
- **Accept Wildcard Characters:** False ❌
- **Alias:**
  - `Url`

### Output

`<String>` Path of the downloaded tool.
