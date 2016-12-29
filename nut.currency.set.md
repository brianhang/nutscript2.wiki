# Description
```lua
nut.currency.set(symbol, singular, plural)
```
This **shared** sets up the name of the currency so it can be used by [[nut.currency.toString]].

# Parameters
|Name|Description|
|---|---|
|`symbol`|A `string` containing the symbol for the currency. For example, the symbol of the USD is `"$"`.|
|`singular`|A `string` containing the singular form of the currency's name. For example: one _dollar_.|
|`plural`|A `string` containing the plural form of the currency's name. For example: two _dollars_.|

# Side Effects
* The return value of [[nut.currency.toString]] is modified

# Errors
* Both `symbol` and `singular` are not `string`s

# Example
```lua
-- Sets up the EUR currency.
nut.currency.set("€", "euro", "euros")
```