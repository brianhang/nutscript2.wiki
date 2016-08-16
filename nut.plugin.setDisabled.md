# Description
```lua
success = nut.plugin.setDisabled(name, disabled)
```
This **server** function sets whether or not the given plugin will be disabled if it exists. If a plugin is disabled, its hooks will stop running, but this does not guarantee its components, such as plugins within plugin, will be disabled as well. This means a restart may be required after disabling a plugin. Note that changing the state of a plugin is **persistent**.

# Parameters
|Name|Description|
|---|---|
|`name`|The `string` identifier for the plugin.|
|`disabled`|A `boolean` for whether or not the plugin is disabled.

# Side Effects
* The disabled plugins table within the database is altered if the plugin state was changed.
* The [[PluginDisabled|Hooks-PluginDisabled]] hook is called **shared**.

# Errors
* `name` is not a `string`

# Returns
|Name|Description|
|---|---|
|`success`|Whether or not the given plugin's state was changed.|