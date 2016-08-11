# Description
```lua
client = nut.util.findPlayer(name, allowPatterns)
```
This **shared** function finds a player whose name matches the given name. Regular expression patterns may also be used to find a player.

# Parameters
|Name|Description|
|---|---|
|`name`|A `string` to look for within players' names.|
|`allowPatterns`|A `boolean` for whether or not `name` can use regular expression patterns.|

# Errors
* `name` is not a `string`

# Returns
|Name|Description|
|---|---|
|`client`|The player whose name matches. If a player could not be found, `nil` is returned.|

# Example
```lua
-- Lights a bot on fire.
local bot = nut.util.findPlayer("Bot")

if (bot) then
    bot:Ignite(5)
end
```