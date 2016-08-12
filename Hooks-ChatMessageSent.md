# Description
```lua
ChatMessageSent(speaker, recipients, mode, message)
```
This **server** hook is called after a chat message has been sent to recipients.

# Parameters
|Name|Description|
|---|---|
|`speaker`|The `Player` that sent the chat message.|
|`recipients`|A `table` of `Player`s that received the message. Note that this includes `speaker`.|
|`mode`|A `string` identifier for the type of chat message being sent.|
|`message`|A `string` containing the chat message.|

# Example
```lua
-- Ignite recipients of messages that contains fire.
function GM:ChatMessageSent(speaker, recipients, mode, message)
    if (message:find("fire")) then
        for k, v in ipairs(recipients) do
            v:Ignite(5)
        end
    end
end
```