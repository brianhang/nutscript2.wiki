# Description
```lua
nut.plugin.addComponent(name, info)
```
This **shared** function registers a [[PluginComponentStruct]] so features can be added to plugins. Such features include things such as items, entities, etc...

# Parameters
|Name|Description|
|---|---|
|`name`|The `string` identifier for the component.|
|`info`|The [[PluginComponentStruct]] that contains information about the component.|

# Side Effects
* `nut.plugin.components` is modified

# Errors
* `name` is not a `string`
* `info` is not a `table`

