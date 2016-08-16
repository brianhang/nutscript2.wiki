# Description
```lua
success = nut.plugin.load(id, path, name)
```
This **shared** function is used to load a certain plugin at a given file/folder. The plugin is loaded as a file if the path ends with a _.lua_ extension. If the path ends with the _.dat_ extension, then the path is treated as a compressed plugin. Otherwise the path is treated as a folder. If loading a folder, the folder must have a _sh__\<name\>_.lua_ file inside.

When loading, a temporary, global table called `PLUGIN` (or whatever name is in all upper-case) is created which is used to store all the fields of a plugin.

# Parameters
|Name|Description|
|---|---|
|`id`|The `string` identifier for the plugin.|
|`path`|The `string` path to where the plugin file(s) are located.|
|`name`|The _optional_ `string` variable name for containing the plugin's data. By default, the value for this parameter is `"plugin"`.|

# Side Effects
* The `PLUGIN` (or whatever the all-caps version of name is) table exists globally during the function call.
* The function is loaded and its functionality enabled.
* The [[PluginLoaded|Hooks-PluginLoaded]] hook is called after the plugin has been loaded.
* The [[PluginShouldLoad|Hooks-PluginShouldLoad]] hook is called before the plugin is loaded.

# Errors
* `id` is not a `string`
* `path` is not a `string`
* `name` is not a `string`

# Returns
|Name|Description|
|---|---|
|`success`|`true` if the plugin was loaded, `false` otherwise.|