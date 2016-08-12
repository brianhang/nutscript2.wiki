# Description
```lua
fault = CharacterPreCreate(info, context)
```
This **server** hook is called before a character is actually created to do some stuff before a character is made or to stop the creation of a character. If a `string` is returned, then the character creation process will stop. The `string` should contain why the character could not be created.

# Parameters
|Name|Description|
|---|---|
|`info`|A `table` of information about the character. The keys should correspond to character variables set up with [[nut.char.registerVar]].|
|`context`|A `table` that provides some arbitrary information for character creation.|

# Returns
|Name|Description|
|---|---|
|`fault`|A `string` containing the reason why a character could not be made.|

# Example
```lua
-- If a certain context variable was set, cancel the creation process.
function GM:CharacterPreCreate(info, context)
    if (context.nevermind) then
        return "Nevermind, I didn't want a character anyways"
    end
end
```