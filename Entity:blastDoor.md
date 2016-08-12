# Description
```lua
dummy = Entity:blastDoor(velocity, lifeTime, ignorePartner)
```
This **server** function makes a door appear as if it has been knocked off its hinges.

# Parameters
|Name|Description|
|---|---|
|`velocity`|An _optional_ `Vector` for the door's velocity. By default, the velocity is random.|
|`lifeTime`|An _optional_ `number` for how long the door will remain knocked off in seconds. By default, the door remains knocked off for 2 minutes.|
|`ignorePartner`|An _optional_ `boolean` for whether or not the partner door (if it exists) is also knocked off.|

# Side Effects
* The door is hidden and can no longer be interacted with.
* A fake door is made to make it appear as if the door fell down.
* The [[DoorBlasted|Hooks-DoorBlasted]] hook is called after the door has been blasted off its hinges.

# Returns
|Name|Description|
|---|---|
|`dummy`|The door's "ragdoll".|

# Example
```lua
-- Creates a command that knocks down a door if a player is looking at one.
-- The door will "respawn" after 5 seconds.
concommand.Add("kickdoor", function(client, command, arguments)
    local entity = client:GetEyeTrace().Entity

    if (IsValid(entity) and entity:isDoor()) then
        entity:blastDoor(client:GetAimVector() * 100, 5)
    end
end)
```