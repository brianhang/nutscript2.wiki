# Description
```lua
nut.char.insert(info, callback)
```
This **server** function creates a new entry within the database with the given character information.

# Parameters
|Name|Description|
|---|---|
|`info`|A `table` containing character information.|
|`callback`|An _optional_ `function` that is called once the character is inserted. The only parameter is a `number` that is the character's ID. However, the ID may be `nil` if inserting the character failed.|

# Side Effects
* A character is inserted into the database.
* `info` is missing a non-null field.

# Errors
* `info` is not a `table`

# Example
```lua
-- Some variables for the character.
local info = {
    name = "John Doe",
    desc = "A regular person.",
    model = "models/player/police.mdl",
    job = "citizen",
    money = 0,
    data = {
        regular = true,
        person = true
    }
}

nut.char.insert(info, function(id)
    if (id) then
        print("Created character #"..id)
    else
        print("Inserting failed!")
        print(nut.db.lastError)
    end
end)
```