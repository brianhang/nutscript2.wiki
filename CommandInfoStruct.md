# Description
The [[CommandInfoStruct]] is a `table` containing information for creating a NutScript command.

# Fields
|Name|Description|
|---|---|
|`adminOnly`|An _optional_ `boolean` that sets the command to only run when the player is an admin.|
|`allowConsole`|An _optional_ `boolean` for whether or not the server console can use the command.|
|`group`|An _optional_ field that sets the command to only run when the player is part of the given usergroup. This can be a `string` for a single group or a `table` containing `string`s for multiple usergroups.|
|`onCanRun`|An _optional_ server-side `function` that is called to see whether or not a player can run this command. The only parameter is the player being tested.|
|`onRun`|A server-side `function` that is called when the command is being ran by a player. The arguments are the player that is running the command and a table containing arguments for the command. The player will always be valid unless `allowConsole` is set. If the console uses the command, then the player will not be a valid player.|
|`superAdminOnly`|An _optional_ `boolean` that sets the command to only run when the player is a super admin.|
|`syntax`|An _optional_ `string` that describes the parameters of the command. The proper style is to have the parameters separated by a single space. Required parameters will be surrounded by `<` and `>` while optional parameters will be surrounded by `[` and `]`. For each parameter, state the type of the parameter (player, boolean, string, number, etc...) followed by the name of the parameter with a single space between the parameter type and the parameter name.|