# Description
```lua
Character:setOwner(newOwner, callback)
```
This **server** function transfers the ownership of the character to another player.

# Parameters
|Name|Description|
|---|---|
|`newOwner`|A `string` containing the new owner's 64-bit SteamID. This can also be a `Player`.|

# Side Effects
* The character is transferred to the new owner.
* The previous owner is kicked from this character.
* `callback` is called after the transfer is done.

# Errors
* `newOwner` is neither a `string` nor a `Player`

# Notes
* If `newOwner` is the same as the current owner, the function does nothing else.
* It is undefined behavior if the `newOwner` is a `string` that does not have a valid 64-bit SteamID.