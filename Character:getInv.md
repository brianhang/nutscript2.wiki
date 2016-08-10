# Description
```lua
inventory = Character:getInv(...)
```
This **shared** function retrieves the [[Inventory|Objects-Inventory]] object for a given character.

# Parameters
|Name|Description|
|---|---|
|`...`|The parameter(s) depend on the implementation.|

# Returns
|Name|Description|
|---|---|
|`inventory`|The [[Inventory|Objects-Inventory]] object that belongs to the character.|

# Example
```lua
-- Creates a command that gives players an apple.
concommand.Add("giveapple", function(client, command, arguments)
    -- Get the player's loaded character.
    local character = client:getChar()

    -- Make sure the character exists.
    if (character) then
        character:getInv():add("apple")
    end
end)
```