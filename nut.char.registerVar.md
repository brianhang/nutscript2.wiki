# Description
```lua
nut.char.registerVar(name, properties)
```
This **shared** function adds a variable for a character. Character variables can be used to add features for characters.

# Parameters
|Name|Description|
|---|---|
|`name`|The `string` name of the variable.|
|`properties`|A list of properties for the variable. See [[CharVarStruct]].|

# Side Effects
* The [[Character|Objects-Character]] metatable is modified.

# Errors
* `properties` is not a `table`