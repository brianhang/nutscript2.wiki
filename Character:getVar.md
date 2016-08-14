# Description
```lua
value = Character:getVar(key, default)
```
This **shared** function returns the value of a temporary variable for the character.

# Parameters
|Name|Description|
|---|---|
|`key`|The `string` identifier for the data value.|
|`default`|The value to return if one could not be found.|

# Errors
* `key` is not a `string`

# Returns
|Name|Description|
|---|---|
|`value`|The temporary variable value corresponding to `key`.|
