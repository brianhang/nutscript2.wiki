# Description
```lua
canRun = nut.command.canRun(client, command)
```
This **server** function determines whether or not `client` can run the given command. If `client` is the server console, then the command can be ran only if `allowConsole` is set for the command.

# Parameters
|Name|Description|
|---|---|
|`client`|The `Player` to test for command access.|
|`command`|A `string` containing the name of the command.|

# Errors
* `command` is not a `string`
* `info` does not contain `onRun`

# Returns
|Name|Description|
|---|---|
|`canRun`|`true` if `client` can run the command, `false` otherwise.|