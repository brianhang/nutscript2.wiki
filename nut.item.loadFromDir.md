# Description
```lua
nut.item.loadFromDir(path)
```
This **shared** function finds all files within the given directory and loads them as items.

# Parameters
|Name|Description|
|---|---|
|`path`|The `string` path to the item directory.|

# Side Effects
* Items within the given directory are loaded.
* `nut.item.list` is modified.

# Errors
* `path` is not a `string`

# Example
```lua
nut.item.loadFromDir("items")
```