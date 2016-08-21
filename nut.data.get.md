# Description
```lua
value = nut.data.get(key, default, ignoreMap, global, refresh)
```
This **shared** function returns the last set data value for the given `key`. If the key could not be found, then `default` is returned instead.

# Parameters
|Name|Description|
|---|---|
|`key`|The identifier for the data value.|
|`default`|The value to return if the data value could not be found.|
|`ignoreMap`|A `boolean` for whether or not the data is stored only for the current map.|
|`global`|A `boolean` for whether or not the data value is only for the current gamemode.|
|`refresh`|If `true` then the value is forced to be read from disk.|

# Side Effects
* The data file may be read from disk.

# Returns
|Name|Description|
|---|---|
|`value`|The last set value if found, otherwise `default` is returned.|

# Example
```lua
print("foo was set to "..nut.data.get("foo", "nothing")..".")
```