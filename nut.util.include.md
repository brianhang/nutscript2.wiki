# Description
```lua
result = nut.util.include(path, state)
```
This **shared** function includes a file with appropriate handling of client-side Lua files. This is done by checking if the path of the file contains _sh__, _cl__, or _sv__ for shared, client, and server respectively.

# Parameters
|Name|Description|
|---|---|
|`path`|The `string` path to the file to include.|
|`state`|An _optional_ `string` to force which state to include the file in. The optionals are `"server"`, `"client"`, or `"shared"`.|

# Side Effects
* The file is included.

# Errors
* `path` is not a `string`

# Returns
|Name|Description|
|---|---|
|`result`|Whatever the included file returns.|

# Example
```lua
-- Includes another shared file.
nut.util.include("sh_a.lua")

-- Includes a client file for an HUD.
nut.util.include("cl_hud.lua")

-- Includes the file server-side only.
nut.util.include("sv_b.lua")
```