# Description
```lua
success, reason = nut.char.create(info, callback)
```
This **server** function uses the given character information to insert a new character into the database and create a [[Character|Objects-Character]] object that can be used afterwards. This function also validates the information given.

# Parameters
|Name|Description|
|---|---|
|`info`|A `table` of information about the player. The keys should correspond to character variables set up with [[nut.char.registerVar]].|
|`callback`|An _optional_ `function` that runs once the character is made. The only parameter for the callback is the new [[Character|Objects-Character]] object.|

# Side Effects
* A character is inserted into the database.
* A [[Character|Objects-Character]] object is made with the given information.
* The made [[Character|Objects-Character]] object is stored in `nut.char.list`.

# Errors
* `info` is not a `table`
* `info` contains a character variable that has not been set up with [[nut.char.registerVar]]

# Returns
|Name|Description|
|---|---|
|`success`|A `boolean` for whether or not the character was created.|
|`reason`|If `success` is `false`, then this is a `string` containing the reason for no success.|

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

-- Create the character with the information above.
nut.char.create(info, function(character)
    -- Welcome the character once made.
    print("Welcome to the world, "..character:getName().."!")
end)
```