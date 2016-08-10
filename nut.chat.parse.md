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
* `message` is not a `string`

# Returns
|Name|Description|
|---|---|
|`mode`|The type of chat message that should be used.|
|`newMessage`|The message that should be spoken.|
|`context`|A `table` of arbitrary data about the chatted text.|