# Description
```lua
nut.team.loadClasses(path)
```
This **shared** function loads a class from a given path to a file.

# Parameters
|Name|Description|
|---|---|
|`path`|A `string` for the path to the class's file.|

# Side Effects
* `nut.team.classes` is modified

# Errors
* `path` is not a `string`

# Example
```lua
nut.team.loadClasses("classes/sergeant.lua")
```