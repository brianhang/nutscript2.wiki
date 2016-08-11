# Description
```lua
width, height = nut.util.drawText(text, x, y, color, alignX, alignY, font, alpha)
```
This **client** function draws text with a shadow.

# Parameters
|Name|Description|
|---|---|
|`text`|What to display as text.|
|`x`|The `number` for the x-coordinate of the text.|
|`y`|The `number` for the y-coordinate of the text.|
|`color`|An _optional_ `Color` object for the color of the text. By default, the color is white.|
|`alignX`|The _optional_ x-axis alignment of the text. See [TEXT_ALIGN enums](https://wiki.garrysmod.com/page/Enums/TEXT_ALIGN). By default this is left aligned.|
|`alignY`|The _optional_ y-axis alignment of the text. See [TEXT_ALIGN enums](https://wiki.garrysmod.com/page/Enums/TEXT_ALIGN). By default, this is top aligned.|
|`font`|An _optional_ `string` for the font name. By default this is a 12 pt. Arial font.|
|`alpha`|An _optional_ `number` for how transparent the text is. This ranges from 0 to 255.|

# Side Effects
* Shadowed text is drawn on the screen.

# Errors
* `x` is not a `number`
* `y` is not a `number`

# Returns
|Name|Description|
|---|---|
|`width`|The width of the drawn text in pixels.|
|`height`|The height of the drawn text in pixels.|

# Example
```lua
-- Draws text at the top left corner.
hook.Add("HUDPaint", "DrawText", function()
    nut.util.drawText("Hello world!", 32, 32)
end)
```