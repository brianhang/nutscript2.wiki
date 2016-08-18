# Description
```lua
nut.db.select(tableName, fields, condition, callback, limit, order)
```
This **server** function runs a selection query for the given fields in the `tableName` table. Rows are only selected if they satisfy `condition`. The results of the selection can be set using the `order` parameter.

# Parameters
|Name|Description|
|---|---|
|`tableName`|A `string` containing which `table` to select data from.|
|`fields`|A `table` of fields to select from. If `fields` is not a table, all fields will be selected. If `fields` is empty, then the function does nothing.|
|`condition`|An _optional_ `string` that determines whether or not a row is selected.|
|`callback`|An _optional_ `function` that is called after the query is finished. The only parameter is `result`. If no errors were encountered, then `result` is a table containing the selected rows. Otherwise, `result` is `nil`.|
|`limit`|An _optional_ `string` or `number` to limit the number of selections. By default there is no limit.|
|`order`|An _optional_ `string` for ordering the selection.|

# Side Effects
* The database is queried for rows.

# Example
```lua
-- Find all characters that have the police model and get their character ID and name.
-- Note that results are sorted by name.
nut.db.select("characters", {"id", "name"}, "model = 'models/police.mdl'", function(result)
    -- Print all characters found.
    if (result) then
        for k, v in ipairs(result) do
            print("Found officer "..v.name.." with ID #"..v.id)
        end
    end
end, nil, "name")
```