# Description
```lua
nut.db.query(query, callback)
```
This **server** function runs a regular query.

# Parameters
|Name|Description|
|---|---|
|`query`|The query to execute.|
|`callback`|An optional function that is called after the query is finished. The parameters for the function is a boolean `success` for if the query was successful. If successful, then the second parameter is a table `result` with the results of the query. Otherwise, `result` is a string containing the query error message.|

# Side Effects
* An query is ran on the database.