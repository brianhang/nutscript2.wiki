# Description
```lua
-- Server-side:
success, reason = nut.command.run(client, command, ...)

-- Client-side:
success, reason = nut.command.run(command, ...)
```
This **shared** function runs the given command with the given arguments. If this function is called client-side, then the client notifies the server that the command is being ran.

# Parameters
|Name|Description|
|---|---|
|`client`|On the server, this is the `Player` that is running the command.|
|`command`|A `string` containing the name of the command.|
|`...`|A variable number of arguments that are passed to the command's `onRun` function.|

# Side Effects
* The desired command is ran.
* The [[CommandRan|Hooks-CommandRan]] hook is called if the command ran and succeeded.
* The [[CommandFailed|Hooks-CommandFailed]] hook is called if the command ran and failed.

# Errors
* `command` is not a `string`

# Returns
|Name|Description|
|---|---|
|`success`|`true` if the command ran successfully, `false` otherwise.|
|`reason`|If `success` is `false`, this is the reason why. By default, this is an empty string.|

# Example
```lua
-- Run the test command on the first player with various arguments.
nut.command.run(Entity(1), "test", "a", "b", "c", 1, 2, 3)
```

# Notes
* The maximum number of command arguments is 256.
* For the client, there is a cooldown of 0.1 seconds until the next command can be ran.