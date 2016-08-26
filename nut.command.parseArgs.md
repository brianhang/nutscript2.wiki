# Description
```lua
arguments = nut.command.parseArgs(message)
```
This **shared** function converts the given message (which should not include the command being ran) into a `table` of command arguments. The arguments are found by splitting the message by spaces. However, arguments can be enclosed by single or double quotation marks to allow for spaces.

# Parameters
|Name|Description|
|---|---|
|`message`|The `string` to parse for arguments.|

# Errors
* `message` is not a `string`

# Returns
|Name|Description|
|---|---|
|`arguments`|A `table` containing arguments for a command.|