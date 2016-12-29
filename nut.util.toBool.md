# Description
```lua
truth = nut.util.toBool(value)
```
This **shared** function converts arbitrary values into a boolean equivalent using the following rules:

1. If `value` is a `string`, then the function returns `true` if the string is `"1"`, `"true"`, `"t"`, or `"yes"`. Note that case is insensitive.

2. If `value` is a `number`, then non-zero values are considered true.

3. Otherwise, `true` is returned if `value` is not `nil` nor `false`.

# Parameters
|Name|Description|
|---|---|
|`value`|The value to convert into a boolean value.|

# Returns
|Name|Description|
|---|---|
|`truth`|Whether or not the value is `true` or `false`.|