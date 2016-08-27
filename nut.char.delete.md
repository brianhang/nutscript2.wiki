# Description
```lua
nut.char.delete(id, callback, temporary)
```
This **server** function deletes a character whose ID matches `id`. `callback` is called after the character has been deleted.

# Parameters
|Name|Description|
|---|---|
|`id`|A `number` that is the ID of the desired character.|
|`callback`|An _optional_ `function` that runs once the character has been deleted. At this point there is no more access to the character.|
|`temporary`|An _optional_ `boolean` on the server which causes the character to not be permanently deleted. This is useful for just destroying [[Character|Objects-Character]] objects.|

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