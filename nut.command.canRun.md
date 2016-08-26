# Description
```lua
canRun = nut.command.canRun(client, command)
```
This **server** function determines whether or not `client` can run the given command.

# Parameters
|Name|Description|
|---|---|
|`client`|The `Player` to test for command access.|
|`command`|A `string` containing the name of the command.|

# Errors
* `command` is not a `string`

# Returns
|Name|Description|
|---|---|
|`canRun`|`true` if `client` can run the command, `false` otherwise.|