# What are plugins?
Plugins are small add-ons which add specific functionality to your roleplay gamemode. Plugins make it easy to add and remove features without needing to modify the code for a schema or framework directly. This means one does not need to worry about having to manually change code when the framework/schema updates. It is recommended to use plugins when changing the functionality of the framework.

# Plugins come in many forms.
* **Single file plugins** are plugins that just come packaged in a single file. Plugin components are not loaded for single file plugins, so all functionality is located within the file. These types of plugins are good for small plugins. Single file plugins are always loaded shared.
* **Folder plugins** are plugins that can have multiple files. The only required file is the _sh_plugin.lua_ file. Unlike single file plugins, folder plugins can have plugin components.
* **Data plugins** are folder plugins that have been compressed into a single file and are located within the data folder. This is useful for dynamically created plugins.

# Where can I find plugins?
Plugins are not found in a central location as anyone can create plugins. But you can start looking at the [NutScript forums](https://nutscript.rocks/community/forumdisplay.php?fid=8) for some community made plugins.

# How can I create my own plugin?
Check out the [[creating plugins tutorial|Tutorials-CreatingPlugins]].