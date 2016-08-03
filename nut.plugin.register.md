# Description
```lua
nut.plugin.register(plugin)
```
This **shared** function adds the given plugin to the `nut.plugins` list with its key for the table being the plugin's `identifier` field. The `PLUGIN:onRegister()` hook is also called if it exists.

# Parameters
|Name|Description|
|---|---|
|`plugin`|A table containing plugin information.|

# Errors
* `plugin` is not a table
* `plugin` does not have a `identifier` key

# Side Effects
* The plugin is added to the `nut.plugins` table.
* The [[PluginRegistered|Hooks-PluginRegistered]] hook is called.