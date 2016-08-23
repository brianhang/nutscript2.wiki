# Description
```lua
fault = nut.chat.send(speaker, mode, message)
```
This **server** function sends a chat message with the given mode to the appropriate recipients.

# Parameters
|Name|Description|
|---|---|
|`speaker`|The player that is talking.|
|`mode`|The `string` identifier for the type of chat message being sent.|
|`message`|The message to send.|

# Fault
|Name|Description|
|---|---|
|`fault`|If this is a `string`, then the message failed to be sent. This `string` contains why the message failed to be sent.|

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