# Description
```lua
Character:setClass(classID)
```
This **server** function sets the character's class to the one that corresponds to the given class ID.

# Parameters
|Name|Description|
|---|---|
|`classID`|The `number` that is the index for the desired class.|

# Side Effects
* The character's class is changed.
* The [[CharacterClassChanged|Hooks-CharacterClassChanged]] hook is called after the class has been changed.

# Errors
* `classID` is not a `number`