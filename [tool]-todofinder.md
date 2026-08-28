ok so in truth there's no reason not to distribute this along with the engine but it just feels excessive to do so. the wordcounter stays but this is only useful for longer scripts.

save as .lua and run with `lua todofinder.lua`. this prints to the terminal every comment starting with `TODO`, along with its line.

if you're using those `!debug` [placeholder images](https://github.com/solflo/loveletter/wiki/%5Bengine%5D-placeholder-images) it can count them separately, as well as counting if you have any leftovers in your script.

```lua
#!/usr/bin/env lua

doc = arg[1] --- script accepts one argument, the file to be counted
lineNum = 0
todoCount = 0
imgTodoCount = 0
debugCount = 0

if doc == nil then --- check if argument got passed
    local default = io.open("script.txt","r") --- defaults to ll engine's default script name
    if default ~= nil then
        doc = "script.txt"
    else
        print("no argument...")
        return
    end
end

for line in io.lines(doc) do
    todo = string.match(line, "^!%-%-%sTODO")
    debugTodo = string.match(line, "^!debug%sTODO")
    debug = string.match(line, "^!debug")
    lineNum = lineNum + 1

    if todo ~= nil then --- if a TODO comment
        todoList = string.gsub(line, "^!%-%-%s", "")
        print("ln " .. lineNum, todoList)
        todoCount = todoCount + 1
    end

    if debugTodo ~= nil then --- if a debug TODO comment
        todoList = string.gsub(line, "^!debug%s", "")
        print("ln " .. lineNum, todoList)
        todoCount = todoCount + 1
        imgTodoCount = imgTodoCount + 1
    end

    if debug ~= nil then
        print("ln " .. lineNum, debug)
        debugCount = debugCount + 1
    end

end

if todoCount == 0 then
    print('\27[1;32m' .. "\n== no TODOs ^_^ ==\n" .. '\27[0m')
else
    print("\nimage TODO count: " .. imgTodoCount .. "\ntotal TODO count: " .. todoCount)
end

print('stray debugs: ' .. debugCount)
```