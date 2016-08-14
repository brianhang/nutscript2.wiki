# Description
```lua
Character:setData(key, value)
```
This **server** function sets a persistent variable for the character. Note that character data is always networked to the owner.

# Parameters
|Name|Description|
|---|---|
|`key`|A `string` identifier for the variable.|
|`value`|What to set the variable to.|

# Side Effects
* The database is updated.
* The owner is notified of the data.