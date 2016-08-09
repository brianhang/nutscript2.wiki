# Description
```lua
character = nut.char.new(id)
```
This **shared** function creates a [[Character|Objects-Character]] object with the given ID and inserts it into `nut.char.list`. This function does _not_ insert the character into the database.

# Parameters
|Name|Description|
|---|---|
|`id`|The `number` ID for the player.|

# Side Effects
* `nut.char.list` is modified

# Errors
* `id` is not a number

# Returns
|Name|Description|
|---|---|
|`character`|The new [[Character|Objects-Character]] object.|

# Example
```lua
local character = nut.char.new(math.random(1, 100))
character:setName("Carl")

print(character:getName().."'s ID is "..character:getID())
```