# Description
```lua
nut.chat.send(speaker, mode, message)
```
This **server** function sends a chat message with the given mode to the appropriate recipients. If the given `mode` is not a valid chat mode, the message is not sent.

# Parameters
|Name|Description|
|---|---|
|`speaker`|The player that is talking.|
|`mode`|The `string` identifier for the type of chat message being sent.|
|`message`|The message to send.|

# Errors
* `speaker` is not a valid player
* `message` is not a `string`

# Side Effects
* The [[ChatMessageAdjust|Hooks-ChatMessageAdjust]] hook is called to change the chat message.
* The [[ChatMessageSent|Hooks-ChatMessageSent]] hook is called after the player sent a chat message.
* The [[ChatMessageReceived|Hooks-ChatMessageReceived]] hook is called on the client for recipients.

# Example
```lua
-- Makes a random person yell.
local randomPlayer = table.Random(player.GetAll())

nut.chat.send(randomPlayer, "y", "I am yelling!")
```