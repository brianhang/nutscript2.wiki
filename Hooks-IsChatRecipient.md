# Description
```lua
isRecipient = IsChatRecipient(speaker, listener, mode, message, context)
```
This **shared** hook is called while the recipients for a chat message are being found. This hook allows one to overwrite the recipient state of a player.

# Parameters
|Name|Description|
|---|---|
|`speaker`|The `Player` that is chatting.|
|`listener`|A `Player` that is being tested for being a recipient.|
|`mode`|A `string` containing the identifier for the message type.|
|`message`|A `string` containing the message.|
|`context`|A `table` containing arbitrary information about the message. This may be `nil`.| 

# Returns
|Name|Description|
|---|---|
|`isRecipient`|`true` if the listener can hear the speaker.|

# Example
```lua
-- Makes any chat message global.
function GM:IsChatRecipient(speaker, listener, mode, message, context)
    return true
end
```