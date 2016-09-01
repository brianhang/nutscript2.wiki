# Description
```lua
CharacterTransferred(character, oldOwner, newOwner)
```
This **server** hook is called when ownership of a character has been transferred to another player using [[Character:setOwner]].

# Parameters
|Name|Description|
|---|---|
|`character`|The [[Character|Objects-Character]] being transferred.|
|`oldOwner`|A `string` containing the 64-bit SteamID of the previous owner.|
|`newOwner`|A `string` contianing the 64-bit SteamID of the new owner.|