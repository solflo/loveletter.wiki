(written @ v1.2.7)

displays a blank rectangle with text in places where you call `!debug whatever`, the size of the default background image.

recommend commenting out all of this before release, just in case.

## step 1

add to `function reset()`: `debugImg = false`

## step 2

add to `function parseTags()`:

### step 2.1

after the comments syntax:

```lua
if tag == "!debug" then
    debugImg = true
    missingImg = string.gsub(script[currentLine], tag .. " ", "") --- removes tag from line
    table.remove(script, currentLine) --- removes line
    parseTags()
end
```

### step 2.2

under `if tag=="!BG`, when `isHide == true`:

`debugImg = false`

## step 3

add to `function draw()`, before displaying the current image:

```lua
if debugImg == true and currentImg == nil then
    love.graphics.setColor(0,0,0,1)
    love.graphics.rectangle("fill", imgX, imgY, imgSize[1], imgSize[2]) --- mode, x, y, width, height, rx, ry, segments
    love.graphics.setColor(1,1,1,1)
    love.graphics.printf(missingImg, imgX + 12, imgY + 12, imgSize[1]-24) --- string, x, y, width
    love.graphics.setColor(textColor)
end
```