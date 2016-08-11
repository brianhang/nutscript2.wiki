# Description
```lua
nut.util.drawBlurAt(x, y, width, height, amount, passes)
```
This **client** function blurs a specified area of the screen.

# Parameters
|Name|Description|
|---|---|
|`x`|The `number` for the starting x-coordinate.|
|`y`|The `number` for the starting y-coordinate.|
|`width`|The `number` for the width of the area to blur.|
|`height`|The `number` for the height of the area to blur.|
|`amount`|An _optional_ `number` for how much blurring to do.|
|`passes`|An _optional_ `number` for how many times to do the blurring.|

# Side Effects
* Part of the screen is blurred.

# Errors
* `x` is not a `number`
* `y` is not a `number`
* `width` is not a `number`
* `height` is not a `number`

# Example
```lua
-- Blur the top left corner of the screen.
hook.Add("HUDPaint", "BlurCorner", function()
    nut.util.drawBlurAt(0, 0, 128, 128)
end)
```