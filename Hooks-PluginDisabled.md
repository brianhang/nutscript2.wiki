# Description
```lua
PluginDisabled(plugin, disabled)
```
This **shared** hook is called when the state of a plugin is changed by a call to [[nut.plugin.setDisabled]].

# Parameters
|Name|Description|
|---|---|
|`plugin`|A `table` containing plugin information.|
|`disabled`|A `boolean` for whether or not the plugin should be disabled.|