# Description
This library provides functions to load items and empty implementations for inventory functions.

# Fields
|Name|Description|
|---|---|
|`list`|Returns a list of all item types.|

# Functions
|Name|Description|
|---|---|
|[[nut.item.load]]|Loads an item from a given file.|
|[[nut.item.loadFromDir]]|Loads all items within a directory.|
|[[nut.item.register]]|Adds a `table` to the list of available items.|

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