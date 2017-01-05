# Description
```lua
success = nut.team.loadout(client, teamID)
```
This **server** function sets up the loadout for `client` with the loadout for the team corresponding to `teamID`. If `teamID` is not a valid team, then the function returns `false` to indicate failure.

If the player is in a class that belongs to the team corresponding to `teamID`, then the class variables override the team variables.

# Parameters
|Name|Description|
|---|---|
|`client`|The `Player` to perform the loadout on.|
|`teamID`|A `number` ID corresponding to the desired team to consider.|

# Side Effects
* `client` weapons/health/armor/speed is modified

# Errors
* `client` is not a `Player`
* `teamID` is not a `number`

# Returns
|Name|Description|
|---|---|
|`success`|`true` if the team is valid, `false` otherwise.|

# Example
```lua
-- Sets up a player with police gear when the bepolice command is ran.
-- Assumes TEAM_POLICE is set up earlier.
concommand.Add("bepolice", function(client)
    if (nut.team.loadout(client, TEAM_POLICE)) then
        client:ChatPrint("Welcome to the force!")
    end
end)
```