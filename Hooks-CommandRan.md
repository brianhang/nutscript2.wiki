# Description
```lua
CommandRan(client, command, arguments)
```
This **server** hook is called after a player has successfully ran a command that was set up with [[nut.command.register]].

# Parameters
|Name|Description|
|---|---|
|`client`|The `Player` that ran the command.|
|`command`|The `string` identifier for the command.|
|`arguments`|A `table` containing arguments for the command.|