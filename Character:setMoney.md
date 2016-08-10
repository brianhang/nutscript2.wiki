# Description
```lua
Character:setMoney(amount)
```
This **server** function sets the character's money to the given amount.

# Parameters
|Name|Description|
|---|---|
|`amount`|The amount to set.|

# Side Effects
* The character's money is changed.

# Errors
* `amount` is not a `number`

# Example
```lua
-- Create a command that takes away all the player's money.
concommand.Add("nomoney", function(client, command, arguments)
    if (client:getChar()) then
        client:getChar():setMoney(0)
    end
end)
```