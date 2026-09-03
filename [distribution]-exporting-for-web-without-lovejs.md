[love note](https://solflo.neocities.org/etc/loveletter/lovenote.html) is a toy version of love letter in pure vanilla javascript. it's intended as an alternative to (but not a replacement for) lovejs. it's also an alternative engine if you don't have access to love2d. read more about it over there / in [its repo](https://github.com/solflo/lovenote).

you can convert from letter to note by copying `lovenote.js`, `index.html` and `stylesheet.css` into your ll directory. `conf.lua` can be converted into `conf.js` by hand or with the lua script below. any visual customizations you have to do by hand though.

**be aware that letter scripts don't have sprite positioning**. the game won't crash, but positioned sprites won't display (until you remove the coordinates¹). i _think_ that's the only conflict, but i haven't tested extensively.

> [1]: one could, of course, edit the relevant function to make the engine simply ignore the coordinates, perhaps using the way love letter handles it as reference. one could also implement sprite positioning but that'll make one want to implement sprite movement and then it's no longer a cute little toy. if sprite positioning (and particularly movement) are important to your game then don't use note, just stick to letter + lovejs. (btw it seems footnotes don't work on wikis? i promised i used the correct syntax. so i had to do it like this)

## converting configuration files

this script converts `conf.lua` into `conf.js`. save as `convert.lua` or whatever and run `lua convert.lua` on your terminal. it's gonna overwrite whatever conf.js you have, be careful if that's important to you! :thumbsup:

```lua
love = {conf = nil}
comfy = require("conf")
t = {
    modules = {}, window = {}, audio = {},
}
love.conf(t)

f = io.open("conf.js", 'w') --- loads the file

s = "const CHARS = {\n" --- init the str

for k,v in pairs(chars) do
    k = string.gsub(k, "!", "")
    s = s .. "\t" .. k .. ": " .. "'" .. v .. "'," .. "\n"
end

s = s .. "}\n\nconst IMGS = {\n"

for k,v in pairs(imgs) do
    s = s .. "\t" .. k .. ": " .. "'" .. v .. "'," .. "\n"
end

s = s .. "}\n\nconst AUDIO = {\n"

for k,v in pairs(audio) do
    s = s .. "\t" .. k .. ": " .. "'" .. v .. "'," .. "\n"
end

s = s .. "}"

f:write(s)
```