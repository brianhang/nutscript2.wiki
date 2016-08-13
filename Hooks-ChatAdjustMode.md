# Description
```lua
newMode = ChatAdjustMode(speaker, message, mode)
```
This **shared** hook is called while a chat message is being parsed. This hook allows for the suggested chat mode to be altered.

# Parameters
|Name|Description|
|---|---|
|`speaker`|The `Player` that is chatting.|
|`message`|A `string` containing the chat message.|
|`mode`|The `string` identifier for the suggested chat mode.|

# Returns
|Name|Description|
|---|---|
|`newMode`|A `string` that is the desired chat mode's identifier.|