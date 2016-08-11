# Description
```lua
nut.team.loadFromDir(teamPath, classPath)
```
This **shared** function loads teams and classes within their respective directories. If `classPath` is not given, then classes will not be loaded.

# Parameters
|Name|Description|
|---|---|
|`teamPath`|The `string` path to where the team files are.|
|`classPath`|An _optional_ `string` to where class files are.|

# Side Effects
* `nut.team.list` is modified
* `nut.team.classes` is modified

# Errors
* `teamPath` is not a `string`

# Example
```lua
nut.team.loadFromDir("jobs", "classes")
```