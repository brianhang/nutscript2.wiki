# Description
```lua
nut.item.load(path, parentItem, isAbstract)
```
This **shared** function loads an item from the given path and registers it so it can be used in the future. If a parent item is specified, the item will inherit the properties of it.

# Parameters
|Name|Description|
|---|---|
|`path`|The `string` path to the item's file.|
|`parentItem`|The _optional_ `string` identifier for the parent item.|
|`isAbstract`|An _optional_ `boolean` for whether or not the item is an abstract item.|

# Side Effects
* `nut.item.list` or `nut.item.abstract` is modified

# Errors
* `path` is not a `string`

# Example
```lua
-- Load a candy item and make it a food (assuming the food base exists).
nut.item.load("items/candy.lua", "food")
```