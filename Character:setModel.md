# Description
```lua
Character:setModel(newModel)
```
This **server** function changes the character's model.

# Parameters
|Name|Description|
|---|---|
|`newModel`|A `string` containing the character's new model.|

# Side Effects
* The owner's player model is changed to `newModel`.

# Errors
* `newModel` is not a `string`