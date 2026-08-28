(written @ v1.2.7)

this one's particularly hacky, and is not a traditional fade like you'd use in renpy:

- it's meant to fade out a track and then fade it back in later, _without pausing_
- it only affects the !MUS layer

it might be possible to use it as a normalstyle fade, more about this when i discuss syntax at the end. i'd suggest just reading the code and reimplementing it yourself. for starters you'd probably want syntax closer to `!MUS track with fade` and `!MUS stop with fade`. 

the logic builds off lynn's [setting timers in simple games](https://lynn.github.io/blog/pico-timers/), so read that before following my steps if you want to understand what's going on. it can also be helpful for other timer based things.

## step 1

in `love.load()`, add:

```luaT = setmetatable({}, {__index = function() return 0 end})`

and

```lua
muted = false
fadeTime = 80 -- how long to fade for, in frames
```

i put the former right at the top and the latter under `--- dealing with audio ---`. but it doesn't really matter.

## step 2

within `love.update(dt)`:

### step 2.1

add:

```lua
for k,v in pairs(T) do --- tick down all timers
    T[k] = math.max(0, v-1)
end

if fading == true then
    fade(direction)
end
```

i put the first loop right at the start, and the second after the `if auto == true` loop. shouldn't matter though.

### step 2.2

replace the mute controls with this:

```lua
if key == "m" then
    if volume == 1.0 then
        volume = 0.0
        muted = true
    elseif volume == 0.0 then
        volume = 1.0
        muted = false
    end
    love.audio.setVolume(volume)
end
```

we're adding the `muted` variable so we don't fade in if someone's muted the game!

## step 3

somewhere under the `FUNCTIONS` header (for example, after `function parsetags()`, add this:

```lua
function fade(direction)
    if muted == true then
        return
    end

    if currentMus ~= nil and currentMus:isPlaying() then
        local vol = currentMus:getVolume()

        if T.fade >= 0 then
            if direction == "out" then
                currentMus:setVolume(T.fade/fadeTime)
            elseif direction == "in" then
                currentMus:setVolume(math.min((fadeTime - T.fade)/fadeTime, 1))
            end
        end
    end
end
```

## step 4

within `function parseTags()`, under `if tag == "!MUS"`:

### step 4.1

add `checkFade = string.match(script[currentLine], "fade")`, right at the top

### step 4.2

replace the big `if` loop with this:

```lua
if isStop == true and currentMus ~= nil then
    love.audio.stop(currentMus)
    currentMus = nil
elseif isStop == true and currentMus == nil then
    return
elseif checkFade == "fade" and currentMus ~= nil then
    fadeOut = string.match(script[currentLine], "fadeout")
    fadeIn = string.match(script[currentLine], "fadein")

    fading = true
    T.fade = 80
    if fadeOut ~= nil then
        direction = "out"
    elseif fadeIn ~= nil then
        direction = "in"
    end
else
    newMusic = string.gsub(script[currentLine], tag .. " ", "") --- removes tag from line
    currentMus = audio[newMusic]
    currentMus:setLooping(true)
    currentMus:play()
end
```

we're adding that `elseif checkFade == "fade"`. change `T.fade = 80` to however long (in frames) you want to fade for. you could hack this to be a parameter etc etc but that's gonna add a lot more code.

## new syntax

you're now gonna use `!MUS fadeout` and `!MUS fadein` whenever you want those things to happen.

i haven't tested much, but i believe it possible to get a little hacky with it to approximate typical fades.

- you can, obviously, `!MUS stop` after fading out a track.
- you can use this to change tracks with `!MUS whatever` while audio is faded out.

however you might need to experiment with timing a bit, because:

- you cannot fade out if no music is playing.
- you cannot fade in if you haven't faded out previously, because volume will already be at 100%.

so adapting this to more traditional purposes is left as an exercise for the reader.