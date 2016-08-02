# Description
```lua
status, result = nut.plugin.loadFromData(data, plugin)
```
This **shared** function fills the given `plugin` table with the stored information from the compressed `data`.

# Parameters
|Name|Description|
|---|---|
|`data`|A string containing the plugin data.|
|`plugin`|A table where the plugin information is stored.|

# Side Effects
* The `plugin` table content is changed.

# Errors
* `data` is not a string
* `plugin` is not a table

# Returns
|Name|Description|
|---|---|
|`status`|`true` if the plugin was loaded, `false` otherwise.|
|`result`|The error message for why the plugin failed to load if `status` is `false`.|