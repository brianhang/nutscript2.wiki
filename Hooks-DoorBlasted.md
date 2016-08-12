# Description
```lua
DoorBlasted(door, dummy)
```
This **server** hook is called after a door has been blasted by a call to [[Entity:blastDoor]].

# Parameters
|Name|Description|
|---|---|
|`door`|The door `Entity` that was blasted.|
|`dummy`|The `door`'s "ragdoll".|

# Example
```lua
-- Set the dummy to be on fire if the door was on fire.
function GM:DoorBlasted(door, dummy)
    if (door:IsOnFire()) then
        dummy:Ignite(10)
    end
end
```