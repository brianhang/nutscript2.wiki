# Description
```lua
isRecipient = IsChatRecipient(speaker, listener, message, mode, context)
```
This **shared** hook is called while the recipients for a chat message are being found. This hook allows one to overwrite the recipient state of a player.

# Parameters
|Name|Description|
|---|---|
|`speaker`|The `Player` that is chatting.|
|`listenr`|A `Player` that is being tested for being a recipient.

# Returns
|Name|Description|
|---|---|
|`isRecipient`|`true` if the listener can hear the speaker.|

# Example
```lua
-- 
function GM:
```