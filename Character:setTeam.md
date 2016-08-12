# Description
```lua
Character:setTeam(teamID)
```
This **server** function sets the character's team to the given team.

# Parameters
|Name|Description|
|---|---|
|`teamID`|The `number` for the desired team's index.|

# Side Effects
* The character's team is changed.
* The player's team is changed.
* The [[CharacterTeamChanged|Hooks-CharacterTeamChanged]] hook is called after the team has been changed.

# Errors
* `teamID` is not a `number`

# Example
```lua
-- Creates a command that sets the player as a police office.
-- Assumes a police team is already made.
concommand.Add("policeme", function(client, command, arguments)
    local character = client:getChar()

    if (character) then
        character:setTeam(TEAM_POLICE)
    end
end)
```