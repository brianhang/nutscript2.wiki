# Description
```lua
ChatMessageReceived(speaker, mode, message)
```
This **client** hook is called when the client receives a chat message from `speaker`. Note that the `speaker` may be the client.

# Parameters
|Name|Description|
|---|---|
|`speaker`|The `Player` that sent the chat message.|
|`mode`|The `string` identifier for the chat mode.|
|`message`|A `string` containing the sent chat message.|