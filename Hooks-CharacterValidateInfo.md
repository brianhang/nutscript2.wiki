# Description
```lua
valid, fault = CharacterValidateInfo(info, context)
```
This **shared** hook is called to check if information for creating a character is valid.

# Parameters
|Name|Description|
|---|---|
|`info`|The `table` of character information to check.|
|`context`|A `table` containing arbitrary information passed from [[nut.char.create]]. This may be an empty table.|

# Returns
|Name|Description|
|---|---|
|`valid`|A `boolean` for whether or not the values are valid.|
|`fault`|A `string` containing the reason why `info` is not valid.|