# Description
```lua
character = Player:getChar()
```
This **shared** function returns a [[Character|Objects-Character]] that is the player's active character. To set a character to be an active character for a player, see [[Character:setup]].

# Returns
|Name|Description|
|---|---|
|`character`|A [[Character|Objects-Character]] object if it exists, `nil` otherwise.|

# Example
```lua
-- Greets a player with their character's name.
concommand.Add("hello", function(client, command, arguments)
    local character = client:getChar()

    if (character) then
        client:ChatPrint("Hello, "..character:getName()..".")
    else
        client:ChatPrint("You don't have a character!")
    end
end)
```