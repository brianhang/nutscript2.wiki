# Description
```lua
message = nut.db.getError()
```
This **server** function returns the last error message encountered.

# Returns
|Name|Description|
|---|---|
|`message`|A string containing the last error message. If there was not an error message, `nil` is returned.|

# Example
```lua
nut.db.query("NOT VALID QUERY", function()
    nut.db.query("SELECT 1 + 1", function(status, result)
        print("Not valid query error: "..nut.db.getError())
    end)
end)
```