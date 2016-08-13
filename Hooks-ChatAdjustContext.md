# Description
```lua
ChatAdjustContext(speaker, mode, message, context)
```
This **shared** hook is called while a chat message is being parsed. Extra information can be set for the chat message by changing `context`.

# Parameters
|Name|Description|
|---|---|
|`speaker`|The `Player` that is chatting.|
|`mode`|A `string` identifier for the type of chat.|
|`message`|A `string` containing the chat message.|
|`context`|A `table` containing arbitrary values for modifying the chat message in the future.|

# Example
```lua
-- If a chat message starts with a question mark, make it an anonymous chat message.
-- Assume that the chat mode does something if context.anonymous is set.
function GM:ChatAdjustContext(speaker, mode, message, context)
    if (message:sub(1, 1) == "?") then
        context.anonymous = true
    end
end
```