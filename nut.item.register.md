# Description
```lua
nut.item.register(item)
```
This **shared** function sets up and adds the given item to the list of all items so it may be used in the future.

# Parameters
|Name|Description|
|---|---|
|`item`|A `table` containing information about the item.|

# Side Effects
* `nut.item.list` or `nut.item.abstract` is changed
* [[ITEM:onRegistered]] is called after the item has been registered.
* [[ITEM:onChildRegistered]] for the parent item is called after the item has been registered.
* The [[ItemRegistered|Hooks-ItemRegistered]] hook is called.

# Errors
* `item` is not a `table`

# Example
```lua
-- Create an item with a random description.
local item = {
    name = "Brick",
    desc = math.random(0, 255)
    id = "Brick",
    model = "models/error.mdl"
}

-- Register the item so it can be used.
nut.item.register(item)
```