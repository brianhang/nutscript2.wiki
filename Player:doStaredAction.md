# Description
```lua
cancelFunc = Player:doStaredAction(entity, time, callback, onCancel, distance)
```
This **server** function starts an action. This allows a certain action to be ran if a player has been staring at an entity for a certain amount of time.

# Parameters
|Name|Description|
|---|---|
|`entity`|The `Entity` that the player should be staring at.|
|`time`|A `number` for how long the player should stare at `entity` in seconds.|
|`callback`|A `function` that is called after the player has been staring at an entity for a certain amount of time. Both the player and the entity are valid when this is called.|
|`onCancel`|An _optional_ `function` that is called when the player looks/moves away from `entity` or `entity`/the player no longer exists.|
|`distance`|An _optional_ `number` for the maximum distance between the player and `entity`. By default, this is `96` units.|

# Side Effects
* A timer is created for staring at the entity.

# Errors
* `callback` is not a `function`
* `time` is not a `number`

# Returns
|Name|Description|
|---|---|
|`cancelFunc`|A `function` that can be called to cancel the stared action.|

# Notes
* Only one stared action can be done at a time.
* If a new stared action is started after one has started, the newer one will overwrite the older stared action.
* Overwriting a stared action does not call the callback nor the `onCancel` function.
* `cancelFunc` will do nothing after the stared action that made it expires.

# Example
```lua
-- Creates a command to remove an entity after staring at it for 5 seconds.
concommand.Add("removethis", function(client, command, arguments)
    local data = {}
        data.start = client:GetShootPos()
        data.endpos = data.start + self:GetAimVector() * 96
    local entity = util.TraceLine(data).Entity

    if (IsValid(entity)) then
        client:doStaredAction(entity, 5, function()
            SafeRemoveEntity(entity)
        end)
    end
end)
```