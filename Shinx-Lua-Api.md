# Shinx Lua API

Shinx exposes a `shinx` global table to all Lua scripts. Scripts placed in `0:\bin\` are automatically loaded at login and can register shell commands. Scripts in `0:\etc\init.lua` run automatically after bin scanning.

---

## Registering Commands

### `shinx.register(name, fn [, description])`
Registers a Lua function as a shell command. The optional description is shown in `lico`.

```lua
shinx.register("hello", function()
    shinx.print("Hello, World!")
end, "prints hello world")
```

Once registered, the command is available in the shell like any built-in.

To handle missing or incorrect arguments, check `shinx.args()` at the start of your function and print a usage line if needed:

```lua
shinx.register("greet", function()
    local args = shinx.args()
    if #args < 1 then
        shinx.print("usage: greet <name>")
        return
    end
    shinx.print("hello, " .. args[1])
end, "greet a user by name")

---

## Output

### `shinx.print(text)`
Prints a line to the console.

```lua
shinx.print("hello")
```

### `shinx.clear()`
Clears the console screen.

```lua
shinx.clear()
```

### `shinx.color(fg [, bg])`
Sets the foreground (and optionally background) console color.

```lua
shinx.color("green")
shinx.color("red", "black")
```

Supported colors: `black`, `darkblue`, `darkgreen`, `darkcyan`, `darkred`, `darkmagenta`, `darkyellow`, `gray`, `darkgray`, `blue`, `green`, `cyan`, `red`, `magenta`, `yellow`, `white`

### `shinx.resetcolor()`
Resets the console color to default.

```lua
shinx.resetcolor()
```

---

## Input

### `shinx.read()`
Reads a line of input from the user with no prompt. Returns a string.

```lua
local input = shinx.read()
```

### `shinx.readline(prompt)`
Prints a prompt and reads a line of input. Returns a string.

```lua
local name = shinx.readline("enter your name: ")
```

---

## System Info

### `shinx.time()`
Returns the current time as a string in `HH:mm:ss` format.

```lua
shinx.print(shinx.time())
```

### `shinx.currentuser()`
Returns the name of the currently logged-in user.

```lua
shinx.print(shinx.currentuser())
```

### `shinx.isroot()`
Returns `true` if the current user is root, `false` otherwise.

```lua
if shinx.isroot() then
    shinx.print("running as root")
end
```

---

## Shell

### `shinx.exec(command)`
Executes a shell command as if the user typed it. Blocked commands (`rm`, `userdel`, `groupdel`, `chown`, `chgrp`, `useradd`) are not available to non-root scripts.

```lua
shinx.exec("echo hello from lua")
```

### `shinx.args()`
Returns a table of arguments passed to the current command.

```lua
local args = shinx.args()
shinx.print("first arg: " .. args[1])
```

### `shinx.params()`
Returns a table of flag parameters (e.g. `-r` → `params["r"] == true`).

```lua
local params = shinx.params()
if params["r"] then
    shinx.print("recursive flag set")
end
```

### `shinx.currentdir()`
Returns the current working directory as a string, always ending with `\`.

```lua
shinx.print(shinx.currentdir())  -- e.g. 0:\
```

### `shinx.setdir(path)`
Changes the current working directory. Returns `true` on success, or `false, error` on failure.

```lua
local ok, err = shinx.setdir("0:\\home\\")
if not ok then
    shinx.print("error: " .. err)
end
```

---

## Filesystem

All paths use `\` as separator. Relative paths are resolved from the current directory. The root drive is `0:\`.

### `shinx.exists(path)`
Returns `true` if the file or directory exists.

```lua
if shinx.exists("0:\\home\\user\\") then
    shinx.print("exists")
end
```

### `shinx.readfile(path)`
Reads a file and returns its contents as a string, or `nil, error` on failure.

```lua
local content, err = shinx.readfile("0:\\etc\\config.txt")
if err then
    shinx.print("error: " .. err)
end
```

### `shinx.writefile(path, data)`
Writes a string to a file. Returns an error string on failure, nothing on success.

```lua
local err = shinx.writefile("0:\\home\\user\\note.txt", "hello")
if err then
    shinx.print("error: " .. err)
end
```

### `shinx.mkdir(path)`
Creates a directory. Returns `true` on success, or `false, error` on failure.

```lua
local ok, err = shinx.mkdir("0:\\home\\user\\docs\\")
```

### `shinx.delete(path)`
Deletes a file or directory. Returns `true` on success, or `false, error` on failure.

```lua
local ok, err = shinx.delete("0:\\home\\user\\note.txt")
```

### `shinx.listdir(path)`
Returns a table of entries in a directory, or `nil, error` on failure. Each entry has `name` and `type` fields (`"file"` or `"dir"`).

```lua
local entries, err = shinx.listdir("0:\\home\\")
if entries then
    for i = 1, #entries do
        shinx.print(entries[i].type .. " -> " .. entries[i].name)
    end
end
```

### `shinx.copyfile(src, dst)`
Copies a file from `src` to `dst`. Returns `true` on success, or `false, error` on failure.

```lua
local ok, err = shinx.copyfile("0:\\home\\a.txt", "0:\\home\\b.txt")
```

### `shinx.movefile(src, dst)`
Moves a file from `src` to `dst`. Returns `true` on success, or `false, error` on failure.

```lua
local ok, err = shinx.movefile("0:\\home\\a.txt", "0:\\home\\b.txt")
```

---

## Permissions

### `shinx.canaccess(path)`
Returns `true` if the current user has access to the given path.

```lua
if not shinx.canaccess("0:\\sys\\") then
    shinx.print("access denied")
end
```

### `shinx.getowner(path)`
Returns the owner of the given path as a string.

```lua
local owner = shinx.getowner("0:\\home\\user\\")
shinx.print("owned by: " .. owner)
```

## System Info (CPU & RAM)

### `shinx.fetchcpu()`

Returns a string describing the CPU.

* If Cosmos cannot detect the CPU, returns `"idk"`.

```lua
local cpu = shinx.fetchcpu()
shinx.print("CPU: " .. cpu)
```

### `shinx.fetchram()`

Returns a string showing RAM usage in MB.

* Format: `<used MB> MB used / <total MB> MB total`
* If Cosmos cannot detect RAM, returns `"idk"`.

```lua
local ram = shinx.fetchram()
shinx.print("RAM: " .. ram)
```

---

## Notes

- Scripts in `0:\bin\` are scanned and executed at login. Any `shinx.register` calls at the top level will register commands for that session.
- The `shinx` global is the only safe API surface. Standard Lua globals `io`, `os`, `debug`, `require`, `dofile`, `loadfile`, and `load` are stripped for security.
- All paths must use `\\` in Lua string literals since `\` is an escape character, e.g. `"0:\\bin\\myscript.lua"`.