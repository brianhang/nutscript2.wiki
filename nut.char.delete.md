# Description
```lua
nut.char.delete(id, callback)
```
This **server** function deletes a character whose ID matches `id`. `callback` is called after the character has been deleted.

# Parameters
|Name|Description|
|---|---|
|`id`|A `number` that is the ID of the desired character.|
|`callback`|An _optional_ `function` that runs once the character has been deleted. At this point there is no more access to the character.|

# Side Effects
* The character is deleted from the database.
* The reference to the character in `nut.char.list` is removed.
* The [[CharacterDeleted|Hooks-CharacterDeleted]] hook is called after the character has been deleted.

# Errors
* `id` is not a `number`

# Example
```lua
-- Deletes character #2.
nut.char.delete(2)
```