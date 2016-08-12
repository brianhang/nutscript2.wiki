# Description
```lua
DatabaseConnectionFailed(reason)
```
This **server** hook is called after the server fails to connect to the database.

# Parameters
|Name|Description|
|---|---|
|`reason`|A `string` containing why the connection failed.|

# Example
```lua
-- Indicate if connecting to the database failed.
function GM:DatabaseConnectionFailed(reason)
    print("Failed to connect to the database.")
    print(reason)
end
```