# Description
```lua
CommandFailed(client, command, arguments, reason)
```
This **server** hook is called after a player has ran a command (that was set up with [[nut.command.add]]) which failed to run properly.

# Parameters
|Name|Description|
|---|---|
|`client`|The `Player` that ran the command.|
|`command`|The `string` identifier for the command.|
|`arguments`|A `table` containing arguments for the command.|
|`reason`|A `string` containing why the command failed to run. Note that this may be an empty string.|