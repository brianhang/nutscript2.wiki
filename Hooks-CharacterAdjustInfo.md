# Description
```lua
CharacterAdjustInfo(info, context)
```
This **server** hook is called before a character is created. This allows for changes to be made to the character creation details.

# Parameters
|Name|Description|
|---|---|
|`info`|A `table` of information about the character. The keys should correspond to character variables set up with [[nut.char.registerVar]].|
|`context`|An _optional_ `table` to provide some arbitrary information for character creation. This is passed along to the hooks mentioned below.|

# Example
```lua
-- Makes all characters have a Jr. suffix in their names.
function GM:CharacterAdjustInfo(info, context)
    info.name = info.name.." Jr."
end
```