# Description
```lua
CharacterCreated(character, context)
```

# Parameters
|Name|Description|
|---|---|
|`character`|The newly created `Character` object.|
|`context`|A `table` containing arbitrary information provided from a call to [[nut.char.create]].|

# Example
```lua
-- Stores a character's "birthday".
function GM:CharacterCreated(character, context)
    character:setData("birthday", os.time())
end
```