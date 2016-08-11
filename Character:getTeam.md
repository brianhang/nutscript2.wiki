# Description
```lua
teamID = Character:getTeam()
```
This **shared** function returns the team that the character is on.

# Returns
|Name|Description|
|---|---|
|`teamID`|The `number` index corresponding to the character's team.|

# Example
```lua
-- Creates a command that shows the player's team.
concommand.Add("whatteam", function(client, command, arguments)
    local character = client:getChar()

    if (character) then
        client:ChatPrint("You are on the "..team.GetName(character:getTeam()).." team.")
    end
end)
```