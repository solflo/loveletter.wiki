[love note](https://solflo.neocities.org/etc/loveletter/lovenote.html) is a toy version of love letter in pure vanilla javascript. it's intended as an alternative to (but not a replacement for) lovejs. it's also an alternative engine if you don't have access to love2d. read more about it over there / in [its repo](https://github.com/solflo/lovenote).

## converting configuration files

this script converts `conf.lua` into `conf.js`. save as `convert.lua` or whatever and run `lua convert.lua` on your terminal. it's gonna overwrite whatever conf.js you have, be careful! :thumbsup:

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