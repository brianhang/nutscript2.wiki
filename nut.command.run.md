# Description
```lua
-- Server-side:
success, reason = nut.command.run(client, command, arguments)

-- Client-side:
success, reason = nut.command.run(command, arguments)
```
This **shared** function runs the given command with the given arguments. If this function is called client-side, then the client notifies the server that the command is being ran.

# Parameters
|Name|Description|
|---|---|
|`client`|On the server, this is the `Player` that is running the command.|
|`command`|A `string` containing the name of the command.|
|`arguments`|An _optional_ `table` of arguments that is passed to the command's `onRun` function.|

# Side Effects
* The desired command is ran.

# Errors
* `command` is not a `string`

# Returns
|Name|Description|
|---|---|
|`success`|`true` if the command ran successfully, `false` otherwise.|
|`reason`|If `success` is `false`, this is the reason why. By default, this is an empty string.|