# Description
```lua
matches = nut.util.stringMatches(a, b)
```
This **shared** function makes several attempts to find any match between `a` and `b`. The following checks are made:
1. Equality
2. Equality without case sensitivity
3. Finding `b` within `a`
4. Finding `b` within `a` without case sensitivity

# Parameters
|Name|Description|
|---|---|
|`a`|The `string` "needle".|
|`b`|The `string` "haystack".|

# Returns
|Name|Description|
|---|---|
|`matches`|Whether or not the strings match.|

# Notes
* If either `a` or `b` is not a `string`, the function returns `false`.