# Description
```lua
nut.db.insert(tableName, data, callback)
```
This **server** function inserts a new row in the `tableName` table. The keys of `data` should correspond to columns within the `tableName` table and the values in `data` will be the actual inserted value.

# Parameters
|Name|Description|
|---|---|
|`tableName`|Which table `data` is inserted into.|
|`data`|The values that will be inserted.|
|`callback`|An optional function that is called after the query is finished. The parameters for the function is a boolean success for if the query was successful. If successful, then the second parameter is a table result with the results of the query. Otherwise, result is a string containing the query error message.|

# Side Effects
* A row is inserted into the database.
* `nut.db.lastID` is updated

# Errors
* `data` is not a table

# Example
```lua
-- Assuming SQLite database is being used.
local QUERY_CREATE_BOX = [[
CREATE TABLE boxes (
    x INTEGER PRIMARY KEY,
    y INTEGER,
    z INTEGER,
    u TEXT,
    v TEXT
);
]]

nut.db.insert("boxes", {
    y = 123,
    z = 456,
    u = "Hello",
    v = "World"
}, function(status, result)
    if (status) then
        print("Inserted box #"..nut.db.getInsertID())
    else
        print("Error: "..result)
    end
end)
```