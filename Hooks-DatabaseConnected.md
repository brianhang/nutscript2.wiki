# Description
```lua
DatabaseConnected()
```
This **server** hook is called after a connection has been successfully made to the database.

# Example
```lua
-- Indicate when a connection has been made.
function GM:DatabaseConnected()
    print("Connected to the database.")
end
```