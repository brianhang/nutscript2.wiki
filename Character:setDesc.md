# Description
```lua
Character:setDesc(newDesc)
```
This **server** function changes the physical description of the character.

# Parameters
|Name|Description|
|---|---|
|`newDesc`|A `string` containing the character's new description.|

# Side Effects
* The owner is notified of the description change.

# Errors
* `newDesc` is not a `string`