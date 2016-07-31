# Description
```lua
nut.plugin.initialize()
```
This **shared** function determines which plugins have been disabled and loads all available plugins included in the framework, schema, _data_ folder, and ns_plugins folder within the _lua_ folder (allows Garry's Mod add-ons to provide NutScript plugins).

# Side Effects
* Plugins that are enabled are loaded.