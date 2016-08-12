# Description
```lua
CharacterAdjustInfo(info, context)
```
This **server** hook is called before a character is created. This allows for changes to be made to the character creation details.

# Parameters
|Name|Description|
|---|---|
|`info`|A `table` of information about the character. The keys should correspond to character variables set up with [[nut.char.registerVar]].|
|`context`|A `table` that provides some arbitrary information for character creation.|

# Example
```lua
-- Makes all characters have a Jr. suffix in their names.
function GM:CharacterAdjustInfo(info, context)
    info.name = info.name.." Jr."
end
```