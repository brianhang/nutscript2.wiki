# Description
```lua
nut.util.includeDir(directory, state, relative)
```
This **shared** function includes all Lua files within a given directory with automatic handling of state using a file's name. Note that `directory` is relative to the gamemode's folder. Note that `directory` must _not_ have a trailing slash.

# Parameters
|Name|Description|
|---|---|
|`directory`|The `string` path to the directory to find Lua files in.|
|`state`|An _optional_ `string` to force which state to include the file in. The optionals are `"server"`, `"client"`, or `"shared"`.|
|`relative`|A `boolean` for whether or not the including should be done relative to the current directory.|

# Side Effects
* All Lua files within the given directory are included.

# Errors
* `directory` is not a `string`

# Example
```lua
-- Includes files within the unittest directory.
nut.util.includeDir("unittest")
```