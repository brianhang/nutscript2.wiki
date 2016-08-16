# Description
```lua
nut.plugin.loadComponents(plugin)
```
This **shared** function loads any added components for the given plugin.

# Parameters
|Name|Description|
|---|---|
|`plugin`|The table containing plugin information.|

# Side Effects
* The state of the gamemode may change depending on what loading a component does.
* The [[PluginLoadComponents|Hooks-PluginLoadComponents]] hook is called.
* The [[PluginComponentShouldLoad|Hooks-PluginComponentShouldLoad]] hook is called for each plugin about to load.

# Errors
* `plugin` is not a table