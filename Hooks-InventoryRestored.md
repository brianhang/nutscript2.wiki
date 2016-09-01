# Description
```lua
InventoryRestored(inventory)
```
This **server** hook is called after the object for an inventory has been loaded using information from the database. The items are not loaded at this point. The only information available is the inventory's owner and ID.

# Parameters
|Name|Description|
|---|---|
|`inventory`|The [[Inventory|Objects-Inventory]] that was restored.|