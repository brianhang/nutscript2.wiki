# Description
```lua
result = nut.db.toString(value, noQuotes)
```
This **server** function converts a value into a `string` that can be used for queries. Quotes will automatically be placed around values that will be stored as text in SQL unless `noQuotes` is `true`.

# Parameters
|Name|Description|
|---|---|
|`value`|Any value that should be converted.|
|`noQuotes`|If `true`, then quotes are not placed around text output.|

# Returns
|Name|Description|
|---|---|
|`result`|The `string` version of the given value.|
