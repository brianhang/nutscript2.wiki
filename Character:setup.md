# Description
```lua
Character:setup(client)
```
This **server** function sets up a `Player` to represent the character and makes the player's active character to be this character. This includes features such as player model, player skin, etc...

# Parameters
|Name|Description|
|---|---|
|`client`|The `Player` to set up.|

# Side Effects
* The given `client` is affected.
* The [[CharacterSetup|Hooks-CharacterSetup]] hook is called.

# Errors
* `client` is not a valid `Player`