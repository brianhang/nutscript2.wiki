# Description
```lua
nut.item.createInv(owner, callback)
```
This **server** function creates a new inventory in the database and creates a new instance to set up a new inventory that belongs to `owner`.

# Parameters
|Name|Description|
|---|---|
|`owner`|A `number` (usually a character's ID) containing the owner of the inventory.|
|`callback`|An _optional_ `function` that runs once the inventory instance for the newly created inventory has been made. The inventory instance is the only parameter to this function.|

# Side Effects
* An inventory is inserted into the database
* An inventory instance is made (which adds an entry to `nut.item.inventories`)

# Errors
* `owner` is not a `number`