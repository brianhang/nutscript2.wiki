# Description
```lua
newName = ChatGetName(speaker, message, context)
```
This **client** hook is called to get the displayed name for a chat message.

# Parameters
|Name|Description|
|---|---|
|`speaker`|The `Player` that spoke the message.|
|`message`|The `string` containing the message's content.|
|`context`|A `table` containing information about the message.|

# Returns
|Name|Description|
|---|---|
|`newName`|A `string` containing the new displayed name. If nothing is returned, the player's name is used.|

# Example
```lua
-- If the message is suppose to be anonymous, make it appear so.
function GM:ChatGetName(speaker, message, context)
    if (context.anon) then
        return "Anonymous"
    end
end
```
