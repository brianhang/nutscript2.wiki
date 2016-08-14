# Description
```lua
Character:setVar(key, value, recipient)
```
This **server** function sets a temporary variable.

# Parameters
|Name|Description|
|---|---|
|`key`|A `string` identifier for the variable.|
|`value`|What to set the temporary variable to.|
|`recipient`|Who to network the variable information to. If this is `nil`, only the owner gets the information. If this is `false`, no one gets the information. If this is a `Player`, then only that player gets the variable networked. If this is a `table`, then `Player`s inside will receive the variable information.|

# Side Effects
* A variable is set for the character.
* The variable is networked to player(s).

# Errors
* `key` is not a `string`