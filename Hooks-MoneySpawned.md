# Description
```lua
MoneySpawned(entity)
```
This **server** is called after a money entity has been created with [[nut.currency.spawn]].

# Parameters
|Name|Description|
|---|---|
|`entity`|The `Entity` for the physical money.|

# Example
```lua
-- Burn any money entity created.
function GM:MoneySpawned(entity)
    entity:Ignite(9999)
end
```