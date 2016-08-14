# Description
```lua
value = Character:getData(key, default)
```
This **shared** function returns a data value for the character that is associated with `key`. If a value has not been set for `key`, then `default` is returned.

# Parameters
|Name|Description|
|---|---|
|`key`|A `string` that is the identifier for the data value.|
|`default`|A value to return if one could not be found.|

# Errors
* `key` is not a `string`

# Returns
|Name|Description|
|---|---|
|`value`|The data value corresponding to `key`.|

# Example
```lua
-- Show a player's CID.
function GM:CharacterSpawned(client, character)
    client:ChatPrint("Your CID is "..character:getData("cid", "unknown")..".")
end
```