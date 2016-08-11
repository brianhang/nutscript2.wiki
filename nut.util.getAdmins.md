# Description
```lua
admins = nut.util.getAdmins(superOnly)
```
This **shared** function returns a list of all players who are administrators.

# Parameters
|Name|Description|
|---|---|
|`superOnly`|A `boolean` for whether or not only super administrators are found.|

# Returns
|Name|Description|
|---|---|
|`admins`|A `table` containing players who are administrators.|

# Example
```lua
-- Demotes all administrators to users.
for k, v in ipairs(nut.util.getAdmins()) do
    v:SetUserGroup("user")
end
```