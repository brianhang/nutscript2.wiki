# Description
```lua
nut.item.restoreInv(id, callback)
```
This **server** function loads the items and data from the database for an inventory with the ID of `id` and creates an instance from the loaded data.

# Parameters
|Name|Description|
|---|---|
|`id`|A `number` (usually a character's ID) containing the owner of the inventory.|
|`callback`|An _optional_ `function` that runs once the inventory has been restored from the database. The only parameter is the inventory instance. Note that the parameter may be `nil` if the inventory could not be found.|

# Side Effects
* An inventory is restored from the database
* Items in the inventory are restored from the database
* `nut.item.instances` and `nut.item.inventories` are modified
* The [[InventoryRestored|Hooks-InventoryRestored]] hook is called after the inventory instance is first made
* The [[InventoryLoaded|Hooks-InventoryLoaded]] hook is called after the inventory has been completely restored

# Errors
* `id` is not a `number`
* `id` is negative