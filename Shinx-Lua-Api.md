# Shinx Lua API

Shinx exposes a `shinx` global table to all Lua scripts. Scripts placed in `/bin/` are automatically loaded at login and can register shell commands. Scripts in `/etc/init.lua` run automatically after bin scanning.

---

## Registering Commands

### `shinx.register(name, fn [, description [, usage]])`

Registers a Lua function as a shell command. The optional description is shown in `help`. The optional usage string is printed when the command is run with `-h`.

```lua
shinx.register("hello", function()
    shinx.writeline("Hello, World!")
end, "prints hello world", "usage: hello")
```

Once registered, the command is available in the shell like any built-in.

Every command supports `-h`, including Lua commands. If a Lua command has no usage string, Shinx prints a generic line:

```text
usage: <name> [-h]
```

The `help` command also shows the description and usage:

```text
help hello
```

To handle missing or incorrect arguments, check `shinx.args()` at the start of your function:

```lua
shinx.register("greet", function()
    local args = shinx.args()
    if #args < 1 then
        shinx.writeline("usage: greet <name>")
        return
    end
    shinx.writeline("hello, " .. args[1])
end, "greet a user by name", "usage: greet <name>")
```

---

## Output

### `shinx.writeline(text)`

Prints a line to the console and automatically appends a newline, moving the cursor to the next row.

```lua
shinx.writeline("hello")
```

### `shinx.write(text)`

Prints text to the console without appending a newline. The cursor remains at the end of the printed text.

```lua
shinx.write("Loading")
shinx.write("...") -- Appears on the same line as "Loading"
```

### `shinx.clear()`

Clears the console screen and resets the cursor to the top-left corner (0,0).

```lua
shinx.clear()
```

### `shinx.setcursor(x, y)`

Sets the cursor position in the console. `x` is the column (usually 0-79) and `y` is the row (usually 0-24).

```lua
shinx.setcursor(10, 5)
shinx.write("*")
```

### `shinx.hidecursor()`

Hides the blinking console cursor. Good for games or text user interfaces to prevent flickering.

```lua
shinx.hidecursor()
```

### `shinx.showcursor()`

Restores the blinking console cursor. Always call this before a script exits if you hid the cursor!

```lua
shinx.showcursor()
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

Reads a line of input from the user with no prompt. Pauses execution until the user presses Enter. Returns a string.

```lua
local input = shinx.read()
```

### `shinx.readline(prompt)`

Prints a prompt and reads a line of input. Pauses execution. Returns a string.

```lua
local name = shinx.readline("enter your name: ")
```

### `shinx.haskey()`

Checks if a key is currently pressed without pausing the script (non-blocking). Returns `true` or `false`.

```lua
if shinx.haskey() then
    shinx.writeline("A key was pressed!")
end
```

### `shinx.getkey()`

Reads a single pressed key (non-blocking) and returns it as a string without echoing it to the screen. Returns `nil` if no key is pressed.

```lua
if shinx.haskey() then
    local key = string.lower(shinx.getkey())
    if key == "w" then
        shinx.writeline("Moved Up!")
    end
end
```

---

## System Info

### `shinx.sleep(ms)`

Pauses the execution of the script for the specified number of milliseconds.

```lua
shinx.writeline("Wait for it...")
shinx.sleep(2000)
shinx.writeline("Done!")
```

### `shinx.time()`

Returns the current time as a string in `HH:mm:ss` format.

```lua
shinx.writeline(shinx.time())
```

### `shinx.currentuser()`

Returns the name of the currently logged-in user.

```lua
shinx.writeline(shinx.currentuser())
```

### `shinx.isroot()`

Returns `true` if the current user is root, `false` otherwise.

```lua
if shinx.isroot() then
    shinx.writeline("running as root")
end
```

### `shinx.fetchcpu()`

Returns a string describing the CPU as reported by Cosmos.

```lua
local cpu = shinx.fetchcpu()
shinx.writeline("CPU: " .. cpu)
```

### `shinx.fetchram()`

Returns a string showing RAM usage in MB. Format: `<used MB> MB used / <total MB> MB total`. If reading RAM fails, returns `"idk"`.

```lua
local ram = shinx.fetchram()
shinx.writeline("RAM: " .. ram)
```

---

## Shell

### `shinx.exec(command)`

Executes a shell command as if the user typed it. Blocked commands (`rm`, `userdel`, `groupdel`, `chown`, `chgrp`, `useradd`, `http`, `net`, `lua`, `passwd`, `su`) are not available to non-root scripts.

```lua
shinx.exec("echo hello from lua")
```

### `shinx.args()`

Returns a table of arguments passed to the current command.

```lua
local args = shinx.args()
if args[1] then
    shinx.writeline("first arg: " .. args[1])
end
```

### `shinx.params()`

Returns a table of flag parameters (e.g. `-r` → `params["r"] == true`).

```lua
local params = shinx.params()
if params["r"] then
    shinx.writeline("recursive flag set")
end
```

### `shinx.currentdir()`

Returns the current working directory as a string, always ending with `/`.

```lua
shinx.writeline(shinx.currentdir())  -- e.g. /home/user/
```

### `shinx.setdir(path)`

Changes the current working directory. Returns `true` on success, or `false, error` on failure.

```lua
local ok, err = shinx.setdir("/home/")
if not ok then
    shinx.writeline("error: " .. err)
end
```

---

## Filesystem

All paths use `/` as separator. Relative paths are resolved from the current directory. The root is `/`.

### `shinx.exists(path)`

Returns `true` if the file or directory exists.

```lua
if shinx.exists("/home/user/") then
    shinx.writeline("exists")
end
```

### `shinx.readfile(path)`

Reads a file and returns its contents as a string, or `nil, error` on failure.

```lua
local content, err = shinx.readfile("/etc/config.txt")
if err then
    shinx.writeline("error: " .. err)
end
```

### `shinx.writefile(path, data)`

Writes a string to a file. Returns an error string on failure, nothing on success.

```lua
local err = shinx.writefile("/home/user/note.txt", "hello")
if err then
    shinx.writeline("error: " .. err)
end
```

### `shinx.mkdir(path)`

Creates a directory. Returns `true` on success, or `false, error` on failure.

```lua
local ok, err = shinx.mkdir("/home/user/docs/")
```

### `shinx.delete(path)`

Deletes a file or directory. Returns `true` on success, or `false, error` on failure.

```lua
local ok, err = shinx.delete("/home/user/note.txt")
```

### `shinx.listdir(path)`

Returns a table of entries in a directory, or `nil, error` on failure. Each entry has `name` and `type` fields (`"file"` or `"dir"`).

```lua
local entries, err = shinx.listdir("/home/")
if entries then
    for i = 1, #entries do
        shinx.writeline(entries[i].type .. " -> " .. entries[i].name)
    end
end
```

### `shinx.copyfile(src, dst)`

Copies a file from `src` to `dst`. Returns `true` on success, or `false, error` on failure.

```lua
local ok, err = shinx.copyfile("/home/a.txt", "/home/b.txt")
```

### `shinx.movefile(src, dst)`

Moves a file from `src` to `dst`. Returns `true` on success, or `false, error` on failure.

```lua
local ok, err = shinx.movefile("/home/a.txt", "/home/b.txt")
```

---

## Permissions

### `shinx.canaccess(path)`

Returns `true` if the current user has access to the given path.

```lua
if not shinx.canaccess("/sys/") then
    shinx.writeline("access denied")
end
```

### `shinx.getowner(path)`

Returns the owner of the given path as a string.

```lua
local owner = shinx.getowner("/home/user/")
shinx.writeline("owned by: " .. owner)
```

---

## Network

Network functions require an active connection. Use the `net` shell command to configure networking before calling these from a script.

### `shinx.netconnected()`

Returns `true` if the system currently has a network configuration, `false` otherwise.

```lua
if not shinx.netconnected() then
    shinx.writeline("no network")
end
```

### `shinx.netstatus()`

Returns a table with the current network configuration. Fields: `connected`, `ip`, `mask`, `gateway`, `dns`, `mode`.

```lua
local s = shinx.netstatus()
shinx.writeline("ip: " .. s.ip)
shinx.writeline("mode: " .. s.mode)
```

### `shinx.netresolve(hostname)`

Resolves a hostname to an IP address string using the configured DNS server. Returns `ip` on success, or `nil, error` on failure.

```lua
local ip, err = shinx.netresolve("example.com")
if ip then
    shinx.writeline("resolved: " .. ip)
end
```

### `shinx.netget(url)`

Performs a blocking HTTP GET request and returns the response body as a string, or `nil, error` on failure. Both `http://` and `https://` URLs are supported.

```lua
local body, err = shinx.netget("http://example.com/index.html")
if body then
    shinx.writeline(body)
end
```

### `shinx.httpserve([root [, port]])`

Starts an HTTP file server on the given root directory and port (default current directory and `8080`). Blocks until `http://<ip>:<port>/stop` is opened. Requires root and an active network connection.

```lua
if shinx.isroot() and shinx.netconnected() then
    shinx.httpserve("/www/", 8080)
end
```

---

## Audio

### `shinx.audio_status()`

Returns a table describing the current audio state.

Fields: `enabled`, `available`, `device`, `driver`, `rate`, `volume`, `playing`, `current`.

```lua
local s = shinx.audio_status()
if s.available then
    shinx.writeline(s.device .. " @ " .. s.rate .. " Hz")
end
shinx.writeline("volume: " .. s.volume .. "%")
```

### `shinx.audio_devices()`

Returns a table of audio output devices. Each entry has `name`, `driver`, `rate`, `channels`, and `bits`.

```lua
local devices = shinx.audio_devices()
for i = 1, #devices do
    shinx.writeline(devices[i].name .. " (" .. devices[i].driver .. ")")
end
```

### `shinx.audio_volume([level])`

Gets or sets the playback volume. Pass a number from `0` to `100` to change it, or call with no arguments to read it. Returns the current volume.

```lua
local volume = shinx.audio_volume()
shinx.audio_volume(50)
```

### `shinx.audio_play(path [, wait [, force]])`

Plays a WAV file. When `wait` is `true`, the call blocks until playback finishes. When `force` is `true`, current playback is stopped first. Returns `true` on success, or `false, error` on failure.

```lua
local ok, err = shinx.audio_play("/home/sound.wav", true)
if not ok then
    shinx.writeline("audio error: " .. err)
end
```

### `shinx.audio_beep([hz [, ms]])`

Plays a short beep. Defaults are `800` Hz for `200` ms. Returns `true` on success, or `false, error` on failure.

```lua
shinx.audio_beep()
shinx.audio_beep(660, 300)
```

### `shinx.audio_stop()`

Stops current playback. Returns the number of stopped outputs.

```lua
shinx.audio_stop()
```

---

## Keyboard

### `shinx.keyboard_layout([name])`

Gets or sets the current keyboard layout. With no arguments it returns the current layout name, for example `us`. With a layout name it applies that layout and returns the new name. On failure it returns `false, error`.

Supported layout names: `us`, `gb`, `es`, `it`, `fr`, `de`, `tr`, `dvorak`.

```lua
local current = shinx.keyboard_layout()
shinx.writeline("layout: " .. current)

local ok, err = shinx.keyboard_layout("es")
if not ok then
    shinx.writeline("keyboard error: " .. err)
end
```

### `shinx.keyboard_layouts()`

Returns a table of supported keyboard layouts. Each entry has `name`, `label`, and `current` fields.

```lua
local layouts = shinx.keyboard_layouts()
for i = 1, #layouts do
    local marker = layouts[i].current and " *" or ""
    shinx.writeline(layouts[i].name .. "  " .. layouts[i].label .. marker)
end
```

The selected layout is saved to `/etc/keyboard.layout` and restored at boot.

---

## GUI

GUI functions allow Lua scripts to create native desktop windows that integrate with the Shinx Desktop. Windows support drawing, mouse input, and keyboard events, and appear alongside built-in apps in the GUI.

GUI draw and widget functions only work when called from inside a draw callback registered with `gui_register`. Calling them outside a draw context does nothing.

Colors can be passed as named strings or as `"R,G,B"` comma-separated values (e.g. `"255,128,0"`).

Supported named colors: `white`, `black`, `red`, `green`, `blue`, `yellow`, `cyan`, `magenta`, `gray`, `darkgray`, `lightgray`, `orange`, `darkblue`, `darkgreen`, `darkred`

Coordinates passed to draw functions are relative to the top-left corner of the window's content area (below the title bar), not the screen.

---

### `shinx.gui_register(id, displayName, drawFn [, keyFn [, x, y, w, h]])`

Registers a Lua GUI window. It is added to the desktop menu (hidden by default) and integrates with the desktop.

- `id` — unique string identifier for the window
- `displayName` — title shown in the title bar
- `drawFn` — name of a global Lua function called every frame to draw the window contents
- `keyFn` — name of a global Lua function called when a key is pressed; receives a table with fields `key` (string, e.g. `"Escape"`, `"A"`), `char` (string, the typed character or `""`), `ctrl`, `shift`, `alt` (booleans). Optional, pass `""` to omit.
- `x, y` — initial screen position in pixels (default: 80, 60)
- `w, h` — window size in pixels (default: 400, 300)

Returns `true` on success.

```lua
function myDraw()
    shinx.gui_rectfill(0, 0, shinx.gui_width(), shinx.gui_height(), "darkblue")
    shinx.gui_label(10, 10, "Hello from Lua!", "white")
end

function myKey(key)
    if key.key == "Escape" then
        shinx.gui_close("myapp")
    end
    if key.ctrl and key.key == "R" then
        -- ctrl+r
    end
end

shinx.gui_register("myapp", "My App", "myDraw", "myKey", 100, 80, 300, 200)
```

### `shinx.gui_close(id)`

Hides the window with the given id.

```lua
shinx.gui_close("myapp")
```

### `shinx.gui_width()`

Returns the usable width of the window content area in pixels.

```lua
local w = shinx.gui_width()
```

### `shinx.gui_height()`

Returns the usable height of the window content area in pixels.

```lua
local h = shinx.gui_height()
```

### `shinx.gui_rectfill(x, y, w, h [, color])`

Draws a filled rectangle. Coordinates are relative to the window content area. Default color is `"white"`.

```lua
shinx.gui_rectfill(10, 10, 100, 50, "red")
```

### `shinx.gui_rect(x, y, w, h [, color])`

Draws a hollow rectangle outline.

```lua
shinx.gui_rect(10, 10, 100, 50, "white")
```

### `shinx.gui_line(x1, y1, x2, y2 [, color])`

Draws a line between two points.

```lua
shinx.gui_line(0, 0, 100, 100, "cyan")
```

### `shinx.gui_mouse()`

Returns the current mouse position relative to the window content area as two values `x, y`. Only works inside a draw callback.

```lua
local mx, my = shinx.gui_mouse()
shinx.gui_label(mx, my, "*", "white")
```

### `shinx.gui_click()`

Returns `true` on the frame the mouse button is pressed. Only works inside a draw callback.

```lua
local mx, my = shinx.gui_mouse()
if shinx.gui_click() then
    if mx > 10 and mx < 110 and my > 10 and my < 60 then
        shinx.writeline("button clicked!")
    end
end
```

### `shinx.gui_button(x, y, w, h, text [, bgColor [, borderColor [, textColor]]])`

Renders a clickable button. Returns `true` only on the frame the button is clicked. Features an automatic hover effect that brightens the background color when the mouse is within its bounds. Defaults: `bgColor` = `"gray"`, `borderColor` = `"white"`, `textColor` = `"white"`.

```lua
if shinx.gui_button(10, 10, 100, 30, "Confirm", "blue", "cyan", "white") then
    shinx.writeline("Action Confirmed")
end
```

### `shinx.gui_label(x, y, text [, color])`

Displays a simple string of text at the specified coordinates. The lightest weight widget for displaying information without borders or backgrounds. Default color is `"white"`.

```lua
shinx.gui_label(10, 10, "System Status: Online", "green")
```

### `shinx.gui_textbox(x, y, w, h, text [, textColor [, bgColor [, borderColor]]])`

Displays a multi-line, non-interactive text block. Automatically wraps text to fit the width `w`. If the content is too long to fit the height `h`, it automatically scrolls to display the most recent lines. Defaults: `textColor` = `"white"`, `bgColor` = `"black"`, `borderColor` = `"gray"`.

```lua
local log = "Error 0x1\nWarning: Low Mem\nSystem Idle..."
shinx.gui_textbox(5, 5, 150, 100, log, "lightgray", "darkblue", "gray")
```

### `shinx.gui_input(id, x, y, w [, placeholder [, bgColor [, borderColor [, textColor]]]])`

Creates a single-line interactive text field. Returns the current string value stored under the unique `id`. When clicked, the field gains focus (indicated by a cyan border and cursor), allowing keyboard input. Defaults: `bgColor` = `"black"`, `borderColor` = `"gray"`, `textColor` = `"white"`.

```lua
local val = shinx.gui_input("main_input", 10, 50, 200, "Type here...", "black", "gray", "white")
```

### `shinx.gui_checkbox(id, x, y, label)`

Draws a 16x16 toggle box and an associated text label. Tracks its boolean state using the provided `id`. Clicking the box toggles the value, which is then returned.

```lua
local isEnabled = shinx.gui_checkbox("toggle_1", 10, 80, "Enable Turbo")
```

### `shinx.gui_progressbar(x, y, w, h, value, max [, color])`

Visualizes a numerical ratio as a filled bar. Automatically calculates and displays the percentage text in the center. If `h` is less than 16px, the text label is hidden to prevent overlap.

```lua
shinx.gui_progressbar(10, 110, 200, 20, 50, 100, "red")
```

### `shinx.gui_clearstate(id)`

Clears the internal memory associated with a specific widget `id`. Resets the text in an input field or the state of a checkbox, and removes focus if the widget was active.

```lua
if shinx.gui_button(10, 150, 60, 20, "Reset") then
    shinx.gui_clearstate("main_input")
end
```

---

## Notes

- Scripts in `/bin/` are scanned and executed at login. Any `shinx.register` calls at the top level will register commands for that session.
- Every command supports `-h`. Lua commands print the usage string passed to `shinx.register`, or `usage: <name> [-h]` when none is provided.
- The `shinx` global is the only safe API surface. Standard Lua globals `io`, `os`, `debug`, `require`, `dofile`, `loadfile`, and `load` are stripped for security.
- All paths use `/` as separator, e.g. `"/bin/myscript.lua"`.
- Network configuration (`net dhcp`, `net static`, `net dns`, `net disconnect`) is managed via shell commands. The `net` command is blocked for non-root scripts.
- `shinx.httpserve` requires root and will return `false, "permission denied"` if called by a non-root user.
- The selected keyboard layout is saved to `/etc/keyboard.layout` and restored at boot. The same layouts are available through the `keyboard` shell command.
- GUI draw functions only work inside a registered draw callback. Calling them outside of a draw context won't work.