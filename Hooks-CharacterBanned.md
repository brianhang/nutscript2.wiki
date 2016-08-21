# Description
```lua
CharacterBanned(character, time, reason)
```
This **server** hook is called whenever a character is banned.

# Parameters
|Name|Description|
|---|---|
|`character`|The [[Character|Objects-Character]] that is being banned.|
|`time`|A `number` that is the length of the ban in _seconds_. If this is `0`, then the ban is permanent.|
|`reason`|A `string` containing the reason for why the character was banned.|

# Example
```lua
-- Bans a player after their character has been banned 3 times.
function GM:CharacterBanned(character, time, reason)
    -- Increment the ban count.
    character:setData("banCount", character:getData("banCount", 0) + 1)

    -- If banned for the third time, reset the counter and ban the player.
    if (character:getData("banCount") >= 3) then
        RunConsoleCommand("banid", "0", character:getOwner(), "kick")

        character:setData("banCount", nil)
    end
end
```