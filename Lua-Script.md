# LuaG Console - lua Script - 0.6.3

LuaG uses [*lua*](https://www.lua.org/) 5.2 scripts. Those scripts have to be put inside the folder `script` (inside `console-userdata`).\
The main file is `main.lua` but it's possible to use multiple files.

## main.lua
This is *the main file* of the game.\
It must contain 2 functions:
- `init()` - called once, should be used to initialize variables and load other script files
- `tick()` - called 60 times per second, should contain ticking and rendering operations

`init()` is called before the game starts, while `tick()` is called while the game is running.

The simplest LuaG program is:\
```lua
function init() end
function tick() end
```

This will do nothing, but the console will run it without problems.

## lua environment
The lua interpreter **does not load** all the default libraries. Only libraries that are necessary for games are loaded.

Loaded: Base, Package, Bit32, Math, Table, String, LuaG Interface.\
Not Loaded: Coroutine, Io, Os, Lua-Java.\
Also, `require` is disabled (you can use `loadscript` instead).

When there is an error, it's logged in the *log file*, that can be opened using the `log` command when in [dev mode](https://github.com/Vulcalien/LuaG-Console/wiki/Dev-Mode).

## Game interface

### Variables

| Name    | Description                 |
| ------- | --------------------------- |
| scr\_w  | width of screen             |
| scr\_h  | height of screen            |
| font\_w | width of font's characters  |
| font\_h | height of font's characters |
| map\_w  | width of game map           |
| map\_h  | height of game map          |

### Functions

| Function                                                   | Description                                                                 |     Returns     |
| ---------------------------------------------------------- | --------------------------------------------------------------------------- | :-------------: |
| loadscript(string script)                                  | Loads and calls a lua script. Path is relative to `console-userdata/script` |       nil       |
| log(string x)                                              | Prints something in the log file                                            |       nil       |
| key(int id) <br> key\_down(int id)                         | Checks if a key is down                                                     |  true or false  |
| key\_pressed(int id)                                       | Checks if a key is pressed                                                  |  true or false  |
| key\_released(int id)                                      | Checks if a key is released                                                 |  true or false  |
| sfx(string sound\_name) <br> sfx\_play(string sound\_name) | Plays a sound contained in the 'sfx' folder                                 |       nil       |
| sfx\_loop(string sound\_name)                              | Loops the sound until sfx\_stop is called                                   |       nil       |
| sfx\_stop(string sound\_name)                              | Stops the sound                                                             |       nil       |
| settransparent(int color)                                  | Sets the color to be ignored when drawing a sprite                          |       nil       |
| clear(int color)                                           | Clears the screen                                                           |       nil       |
| pix(int x, int y, int color, int w\*, int h\*)             | Sets a pixel (or a set of pixels) in the screen                             |       nil       |
| write(string text, int color, int x, int y)                | Draws a text on the screen                                                  |       nil       |
| spr(int id, int x, int y, int scale\*, int spr\_w\*, int spr\_h\*, int rot\*, bool h\_flip\*, bool v\_flip\*) | Draws a sprite on the screen. | nil |
| get\_tile(int x, int y)                                    | Returns the id of the tile at (x, y)                                        | tile's id (int) |
| set\_tile(int x, int y, int id)                            | Modifies the tile at (x, y)                                                 |       nil       |
| maprender(int scale\*, int x\_offset\*, int y\_offset\*)   | Renders the map                                                             |       nil       |

*Optional parameter
