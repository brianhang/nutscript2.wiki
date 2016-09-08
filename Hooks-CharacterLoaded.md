# Description
```lua
CharacterLoaded(character)
```
This **server** hook is called after a character is loaded from the database.

# Parameters
|Name|Description|
|---|---|
|`character`|The `Character` object for the character that was just loaded.|

# Example
```lua
-- Reset character jobs to citizen.
-- Assumes JOB_CITIZEN has been defined for a citizen team.
-- Assumes this code is running in a server file.
function GM:CharacterLoaded(character)
    character:setJob(JOB_CITIZEN)
end
```