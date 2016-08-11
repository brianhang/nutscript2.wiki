# Description
```lua
nut.util.drawBlur(panel, amount, passes)
```
This **client** function blurs the area of the screen under a given panel.

# Parameters
|Name|Description|
|---|---|
|`panel`|The `Panel` that will be blurred.|
|`amount`|An _optional_ `number` for how much blurring to do.|
|`passes`|An _optional_ `number` for how many times to do the blurring.|

# Side Effects
* Part of the screen is blurred.

# Errors
* `panel` is not a `Panel`

# Example
```lua
-- Creates a blurry pop up.
local frame = vgui.Create("DFrame")
frame:SetSize(256, 256)
frame:Center()
frame:MakePopup()
frame.Paint = function(this, w, h)
    nut.util.drawBlur(this)
end
```