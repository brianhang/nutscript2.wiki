# Description
This structure is a `table` containing information about a plugin component. Plugin components are additional parts of a plugin. Rather than hard coding the loading of parts of a plugin, plugin components provide a modular way of extending plugins themselves.

# Fields
|Name|Description|
|---|---|
|`onInclude`|A `function` that is called when files for the component should be included. The first parameter is a `table` containing the plugin that is loading. The second parameter is a `string` for where the plugin is located. Note that the "plugin" may also be the gamemode itself.|
|`onLoaded`|A `function` that is called after all other plugin components have included their files. The only parameter is a `table` containing the plugin that is loading. Note that the "plugin" may also be the gamemode itself.|