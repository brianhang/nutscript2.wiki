# Description
This library provides functions to load items and empty implementations for inventory functions.

# Fields
|Name|Description|
|---|---|
|`list`|A list of all item types.|
|`abstract`|A list of all item types that do not have a complete definition. These items are used as templates for creating other items.|
|`inventories`|A list of all loaded inventory instances.|

# Functions
|Name|Description|
|---|---|
|[[nut.item.createInv]]|Inserts an inventory in the database and creates an instance of it.|
|[[nut.item.load]]|Loads an item from a given file.|
|[[nut.item.loadFromDir]]|Loads all items within a directory.|
|[[nut.item.newInv]]|Creates an instance of an inventory with a given ID and owner.|
|[[nut.item.register]]|Adds a `table` to the list of available items.|
|[[nut.item.restoreInv]]|Loads an inventory from the database into an inventory instance from a given ID.|
|[[nut.item.restoreInvFromOwner]]|Loads an inventory/inventories from the database into instance(s) from a given owner.|

# Extensions
|Name|Description|
|---|---|
|[[Character:getInv]]|Returns an [[Inventory|Objects-Inventory]] object that belongs to the character.|
|[[Inventory:add]]|Adds an item to the inventory.|
|[[Inventory:remove]]|Removes an item from the inventory.|

# Notes
* The empty implementations will error unless overwritten.
* Abstract items are items that are only used as a base class for other items. These items can _not_ be created.
* Items in `items/base` are loaded first as abstract items. Next, single files in `items` are loaded. Finally, items within sub-directories are loaded last.
* The inventory table for the database is created by this library when a connection to the database has been made.