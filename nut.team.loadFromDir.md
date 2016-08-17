# Description
```lua
nut.team.loadFromDir(base)
```
This **shared** function loads teams and classes within `path`. Teams will be loaded from `<base>/teams` and classes will be loaded from `<base>/classes`.

# Parameters
|Name|Description|
|---|---|
|`base`|The `string` path to where the classes and teams are.|

# Side Effects
* `nut.team.list` is modified
* `nut.team.classes` is modified

# Errors
* `path` is not a `string`

# Example
```lua
nut.team.loadFromDir("jobs", "classes")
```