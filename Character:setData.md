# Description
```lua
Character:setData(key, value, recipient)
```
This **server** function sets a persistent variable for the character. By default, the character data is networked to the owner. However, the networking can be controlled with `recipient`.

# Parameters
|Name|Description|
|---|---|
|`key`|A `string` identifier for the variable.|
|`value`|What to set the variable to.|
|`recipient`|An _optional_ parameter for who receives the data. If this is a `Player`, then only that player receives the information. If this is a `table` of `Player`s, then the players receive the information. If this is `false`, then the data is not networked. Otherwise, only the character's owner receives the information.|

# Side Effects
* The database is updated.
* `recipient` has the variable networked to them