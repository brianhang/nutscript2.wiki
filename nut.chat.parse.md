# Description
```lua
mode, newMessage, context = nut.chat.parse(speaker, message)
```
This **shared** function determines which chat mode will be used (which can then be passed on to [[nut.chat.send]]) and the message that should be sent for the chat mode.

# Parameters
|Name|Description|
|---|---|
|`speaker`|The player that is chatting.|
|`message`|The text that the player typed.|

# Errors
* `speaker` is not a valid `Player`
* `message` is not a `string`
* The [[ChatAdjustMode|Hooks-ChatAdjustMode]] hook is called to modify `mode`.
* After, the [[ChatAdjustContext|Hooks-ChatAdjustContext]] hook is called to modify `context`.
* After, the [[ChatAdjustMessage|Hooks-ChatAdjustMessage]] hook is called to change the message.

# Returns
|Name|Description|
|---|---|
|`mode`|The type of chat message that should be used. If a chat mode could not be found, `"unknown"` is returned.|
|`newMessage`|The message that should be spoken.|
|`context`|A `table` of arbitrary data about the chatted text.|

# Example
```lua
-- Beeps whenever a player uses radio chat.
hook.Add("PlayerSay", "BeepOnRadio", function(speaker, message)
    local mode = nut.chat.parse(speaker, message)

    if (mode == "radio") then
        speaker:EmitSound("beep/sound.wav")
    end
end)
```