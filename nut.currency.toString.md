# Description
```lua
result = nut.currency.toString(amount)
```
This **shared** function converts the given numeric amount into a string representation. If `nut.currency.symbol` is set, then the resulting value is `<symbol><amount>`. Otherwise, the format is `<amount> <unit>` where `<unit>` is either `nut.currency.singular` or `nut.currency.plural` depending on which one is the correct one.

# Parameters
|Name|Description|
|---|---|
|`amount`|The amount of money.|

# Errors
* `amount` is not a `number`

# Returns
|Name|Description|
|---|---|
|`result`|The string representation of the given amount.|

# Example
```lua
print("I have "..nut.currency.toString(10).." in my wallet.")
```