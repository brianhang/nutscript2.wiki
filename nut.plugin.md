# Description
This module handles the loading of [[plugins|Plugins]], which act like small add-ons that are loaded by the framework. Plugins should be the main way of adding features to any gamemode you create using the NutScript API. It makes it very easy to add/remove features without making changes to any schema or the framework itself.

# Fields
|Name|Description|
|---|---|
|`disabled`|a list of plugin names that will not have its functionality enabled|
|`components`|a list of extra parts of a plugin that will be loaded (e.g. items, entities, etc...)|

# Functions
|Name|Description|
|---|---|
|[[nut.plugin.addComponent]]|Used to add a component that will allow for additional features to be loaded within plugins.|
|[[nut.plugin.compress]]|Turns a folder plugin into a string that can be used with [[nut.plugin.loadFromData]].|
|[[nut.plugin.load]]|Loads a plugin at a given path.|
|[[nut.plugin.initialize]]|Loads all available plugins (if enabled).|
|[[nut.plugin.isDisabled]]|Returns whether or not a plugin has been disabled.|
|[[nut.plugin.loadComponents]]|Handles the including and loading of plugin components from a given path.|
|[[nut.plugin.loadFromData]]|Uncompresses and sets up a compressed plugin (from [[nut.plugin.compress]]) for use.|
|[[nut.plugin.register]]|Sets up a plugin for use from the given plugin data.|
|[[nut.plugin.setDisabled]]|Sets whether or not a plugin is disabled.|

# Notes
* This module also creates a table called `nut.plugins` which is used to store all loaded plugins. A plugin can be accessed with `nut.plugins.name` where `name` is the name of the plugin.
* When referring to plugin names on this page, the name is the identifier for the plugin (the folder name for folder plugins, the text between the _sh__ prefix and _.lua_ extension for single file plugins, or the text before the _.dat_ extension for data folder plugins).
* For plugin hooks to run, [[hook.Call|http://wiki.garrysmod.com/page/hook/Call]] is overwritten to call them.