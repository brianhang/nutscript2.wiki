# Description
```lua
nut.db.delete(tableName, condition, limit, callback)
```
This **server** function removes rows within `tableName` that fit the given `condition`. The number of rows is limited by `limit`, which can either be a `number` for limiting a certain amount, a `string` for more complex limits, or `nil` for no limit.

# Parameters
|Name|Description|
|---|---|
|`tableName`|The table to delete rows from.|
|`condition`|A string for under which condition a row should be deleted.|
|`limit`|The limit for the number of rows that can be deleted.|
|`callback`|An _optional_ function that is called after the query is finished. The parameters for the function is a boolean `success` for if the query was successful. If successful, then the second parameter is a table `result` with the results of the query. Otherwise, `result` is a string containing the query error message.|

# Side Effects
* Rows are deleted from the database.

# Errors
* `condition` is not a string

# Example
```lua
-- Delete the first character found named "Delete Me"
nut.db.delete("character", "name = 'Delete Me'", 1)
```