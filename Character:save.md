# Description
```lua
Character:save()
```
This **server** function saves the character information to the database.

# Parameters
|Name|Description|
|---|---|
|`callback`|An _optional_ function that is called after the character has been saved. Note that this may be called as the server is shutting down.|

# Side Effects
* The entry for the character in the database is updated.
