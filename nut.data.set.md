# Description
```lua
nut.data.set(key, value)
```
This **shared** function sets a variable that is persistently stored, so it can be accessed even after the server/client stops running.

# Parameters
|Name|Description|
|---|---|
|`key`|An identifier for the value.|
|`value`|The value to store. This can be anything besides functions and some `userdata` types.|

# Side Effects
* The data stored on disk is modified.
* The [[DataSet|Hooks-DataSet]] hook is called.

# Example
```lua
nut.data.set("foo", "bar")
```