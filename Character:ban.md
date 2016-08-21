# Description
```lua
Character:ban(time, reason)
```
This **server** function prevents this character from being used in the future for a given amount of time.

# Parameters
|Name|Description|
|---|---|
|`time`|A `number` for how long to have the character banned in _seconds_. If this is `0` or no arguments are passed, then the ban is permanent. |
|`reason`|An _optional_ `string` for why the character was banned.|

# Side Effects
* The character can no longer be used.
* The [[CharacterBanned|Hooks-CharacterBanned]] hook is called.

