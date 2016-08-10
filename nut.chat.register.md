# Description
```lua
nut.chat.register(mode, info)
```
This **shared** function sets up a new chat mode that can be used for chatting.

# Parameters
|Name|Description|
|---|---|
|`mode`|A `string` that is used to identify the chat mode.|
|`info`|A `table` of properties for the chat mode. See [[ChatModeStruct]].|

# Errors
* `info` is not a `table`

# Example
```lua
nut.chat.register("y", {
    -- The first %s is substituted by the name of the speaker.
    -- The second one is replaced by the newMessage result.
    format = "%s yells \"%s\"",
    color = Color(155, 111, 176),
    chatRange = 512,
    prefix = {"/y", "/yell"}
})
```