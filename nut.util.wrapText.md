# Description
```lua
lines, maxWidth = nut.util.wrapText(text, width, font)
```
This **client** function converts `text` into a list of `string`s where each `string` does not exceed `width` in pixels when drawn.

# Parameters
|Name|Description|
|---|---|
|`text`|The `string` text to wrap.|
|`width`|A `number` for the maximum width of a line.|
|`font`|The `string` font to test the text with. By default, this is a 12 pt. Arial font.|

# Side Effects
* The `surface` font is changed.

# Errors
* `text` is not a `string`
* `width` is not a `number`

# Returns
|Name|Description|
|---|---|
|`lines`|A `table` containing the lines for the wrapped text.|
|`maxWidth`|The width of the longest line in pixels.|

# Example
```lua
-- This draws Lipsum as wrapped text on the top left corner of the screen.
local text = [[
Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem
Ipsum has been the industry's standard dummy text ever since the 1500s, when an
unknown printer took a galley of type and scrambled it to make a type specimen
book. It has survived not only five centuries, but also the leap into electronic
typesetting, remaining essentially unchanged. It was popularised in the 1960s
with the release of Letraset sheets containing Lorem Ipsum passages, and more
recently with desktop publishing software like Aldus PageMaker including
versions of Lorem Ipsum.
]]

local lines, maxWidth = nut.util.wrapText(text, 256, "ChatFont")

hook.Add("HUDPaint", "Lipsum", function()
    -- Calculate the height for the wrapped text.
    local height = #lines * 16

    -- Get the y-coordinate for a line of text.
    local y = 32

    -- Draw a box behind the text.
    surface.SetDrawColor(0, 0, 0, 125)
    surface.DrawRect(32, 32, maxW, height)

    -- Draw the lines.
    for k, v in ipairs(lines) do
        nut.util.drawText(v, 32, y)
        y = y + 16
    end
end)
```