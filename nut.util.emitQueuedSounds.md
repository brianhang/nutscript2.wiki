# Description
```lua
time = nut.util.emitQueuedSounds(entity, sounds, delay, spacing, volume, pitch)
```
This **shared** function plays given sounds one by one from a given entity.

# Parameters
|Name|Description|
|---|---|
|`entity`|The `Entity` to emit sounds from.|
|`sounds`|A `table` of `string` or `table` sounds to emit.|
|`delay`|The _optional_ delay for playing the sounds. By default, the delay is `0`.|
|`spacing`|The _optional_ delay between each sound. By default, the delay is `0.1`.|
|`volume`|An _optional_ `number` for how loud the sound is.|
|`pitch`|An _optional_ `number` for the pitch of each sound.|

# Side Effects
* Sounds are emitted from the given entity.

# Errors
* `sounds` is not a `table`

# Returns
|Name|Description|
|---|---|
|`time`|The total time it takes to play all the sounds, including any delays.|

# Notes
* If `sounds` contains `table` items, then the first item within the `table` is the path to the sound, the second item is the delay before the sound, and the third item is the delay after the sound. For example, if `sounds` was `{{"a.wav", 1, 2}, {"b.wav", 3, 0}}` then _a.wav_ would play after 1 second and _b.wav_ would play after 5 seconds (2 second delay from _a.wav_ and 3 second delay for _b.wav_).

# Example
```lua
-- Creates a command that emits a list of sounds from the player who ran the command.
-- To run, one would type: playsounds a.wav b.wav c.wav
concommand.Add("playsounds", function(client, command, arguments)
    nut.util.emitQueuedSounds(client, arguments)
end)
```