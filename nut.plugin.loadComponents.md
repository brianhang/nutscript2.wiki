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

# Errors
* `plugin` is not a table