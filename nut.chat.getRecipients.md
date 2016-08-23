# Description
```lua
recipients = nut.chat.getRecipients(speaker, mode, message, context)
```
This **shared** function determines which players can hear a chat message being sent. If an invalid chat mode is given, then the function returns an empty `table`.

# Parameters
|Name|Description|
|---|---|
|`speaker`|The player who sent the chat message.|
|`mode`|Then `string` for Which chat mode is being used.|
|`message`|The message is being sent.|
|`context`|An _optional_ `table` of variables that affect the chat message.|

# Side Effects
* The [[IsChatRecipient|Hooks-IsChatRecipient]] hook is called for each player to change the recipient status.

# Errors
* `speaker` is not a valid `Player`

# Returns
|Name|Description|
|---|---|
|`recipients`|A `table` of players that can hear the message being sent.|

# Example
```lua
-- Hook on to whenever someone says anything in chat.
hook.Add("PlayerSay", "SpicyWords", function(client, message)
    -- Only apply to messages containing fire.
    if (message:find("fire")) then
        -- Get all the players that can hear the speaker.
        local listeners = nut.chat.getRecipients(client, "ic", message)

        -- Ignite all the players who hear the fire message.
        for k, v in ipairs(listeners) then
            v:Ignite(10)
        end
    end
end)
```