# Description
```lua
Inventory:load(callback)
```
This **server** function loads the item in the inventory from the database. Note that `callback` does not need to take any parameters. Note that the framework does not provide a default implementation for this function.

# Parameters
|Name|Description|
|---|---|
|`callback`|A `function` to call when the inventory has finished loading all of its items.|

# Side Effects
* Inventory data is loaded from the database 