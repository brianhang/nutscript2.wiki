# Description
```lua
nut.db.connect(sqlModule, callback)
```
This **server** function starts a connection to a database. If `nut.db.connect` is never called, then the `nut.db` system will use SQLite.

# Parameters
|Name|Description|
|---|---|
|`sqlModule`|Which implementation will be used for `nut.db` functions.|
|`callback`|A _optional_ function that is called after a connection is made. NutScript passes a boolean `success` for whether or not the connection was successful.|

# Side Effects
* The `nut.db` function implementations are changed the corresponding given module's functions.
* `nut.db.object` may be changed
* A connection is established to a database.
* The [[DatabaseConnected|Hooks-DatabaseConnected]] hook is called if the connection was successful.
* The [[DatabaseConnectionFailed|Hooks-DatabaseConnectionFailed]] hook is called if the connection failed.

# Errors
* `sqlModule` is not a table
* `sqlModule` does not have the any following keys: `connect`, `query`, and `escape`
* The values for the keys are not functions
* Connection details are missing if required by `sqlModule`

# Example
```lua
-- Set the connection details.
nut.db.hostname = "localhost"
nut.db.username = "root"
nut.db.password = "password"
nut.db.port = 3306
nut.db.database = "nutscript"

-- Connect to a MySQL database using the mysqloo binary module.
nut.db.connect(nut.db.modules.mysqloo, function(success)
    -- If connected, print that we connected. Otherwise, print the
    -- connection error that occured.
    if (success) then
        print("Connected to the database!")
    else
        print("Failed to connect to the database!")
        print(nut.db.getError())
    end
end)
```