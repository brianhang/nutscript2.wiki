# Description
```lua
nut.item.restoreInv(owner, callback, limit)
```
This **server** function loads any inventory (along with its items) from the database that belongs to `owner` and converts those inventories into instances.

# Parameters
|Name|Description|
|---|---|
|`owner`|A `number` (usually a character's ID) containing the owner of the inventory.|
|`callback`|An _optional_ `function` that runs once an inventory has been restored from the database. The only parameter is the inventory instance. Note that the parameter may be `nil` if no inventories could be found that belong to `owner`. The callback is called for every inventory that is restored.|
|`limit`|An _optional_ `number` for the maximum number of inventories that can be loaded.| 

# Side Effects
* Inventory/inventories is/are restored from the database
* Items in the inventories are restored from the database
* `nut.item.instances` and `nut.item.inventories` are modified
* The [[InventoryRestored|Hooks-InventoryRestored]] hook is called after an inventory instance is first made
* The [[InventoryLoaded|Hooks-InventoryLoaded]] hook is called after an inventory has been completely restored

# Errors
* `owner` is not a `number`
* `owner` is negative