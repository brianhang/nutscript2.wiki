# Description
```lua
nut.command.add(name, info)
```
This **shared** function sets up a new command called `name`.

# Parameters
|Name|Description|
|---|---|
|`name`|A `string` containing the name of the command.|
|`info`|A [[CommandInfoStruct]] containing information about the command.|

# Side Effects
* `nut.command.list` is changed.

# Errors
* `name` is not a `string`
* `name` contains a character that is not alphanumeric nor a underscore.
* `info` is not a `table`
* `info` does not contain `onRun`

# Example
```lua
-- Set up a command that ignites the player that runs it.
nut.command.add("igniteme", {
    onRun = function(client, arguments)
        -- How many seconds the player should be ignited for.
        local time = tonumber(arguments[1]) or 10

        client:Ignite(time)
    end
})
```