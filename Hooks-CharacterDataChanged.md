# Description
```lua
CharacterDataChanged(character, key, oldValue, newValue)
```
This **shared** hook is called when a data value has been set for a character using [[Character:setData]].

# Parameters
|Name|Description|
|---|---|
|`character`|The [[Character|Objects-Character]] that had its data changed.|
|`key`|The `string` identifier for the data value.|
|`oldValue`|The previously set value.|
|`newValue`|The newly set value.|

# Example
```lua
-- Detects when the character's class has been changed. This
-- is done since class is really an alias for the class data value.
function GM:CharacterDataChanged(character, key, oldValue, newValue)
    if (key == "class") then
        -- Do something class related.
    end
end
```