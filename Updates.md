# LuaG Console - Updates

## 0.6.3
- **Resize and full-screen**: the console can now be resized or set to full-screen (using `F11`)
- **`log` command**: it opens console's log file in the default text editor
- **Movable cursor in shell**: the shell's cursor can now be moved
- Default *lua* library is not fully loaded anymore for security (a full list on bottom);  
  `require` is also disabled; use `loadscript` instead

[**changelog**](https://github.com/Vulcalien/LuaG-Console-doc/blob/changelogs/0.6.3.md)


## 0.6.2
- Restart game in dev mode (using F7)  
- Game interface can now have many versions: more backward compatibility
<details>
<summary>Bug Fixes</summary>

- console's root path cannot contain spaces
- run <cartridge name> does not work when console is not opened inside its folder
- 'pack' command error message: console-userdata not found prints all the path
- when writing more lines on the shell bottom, characters are hidden
</details>


## 0.6.1
- New GUI for map editor  
- Shell's command history
<details>
<summary>Other changes</summary>

- Paths are now relative to jar file
- '.cartridge-info' file inside cartridge
- Updated shell's rendering
</details>

<details>
<summary>Bug Fixes</summary>

- Sprite Editor's color palette not selecting the correct color
- Editor saves many time even if clicked once
</details>


## 0.6.0
- Sprite Editor  
- New GUI for integrated editor  
- Cartridge files  
- Log System
<details>
<summary>Other changes</summary>

- Sounds can now be inside a subfolder of 'sfx'
- Cmd has now 'ctrl+backspace' to delete a word
- New commands: 'mode', 'files' and 'setup'
</details>

<details>
<summary>Bug Fixes</summary>

- 'maprender' rendering too many tiles
</details>



***



## 0.5.0
API changes:
- sound: added sfx_play, sfx_loop and sfx_stop
- key input: added key_down, key_pressed and key_released
- map: gettile and settile were renamed; now they are get_tile and set_tile

Running mode:
no more 'cmd', 'edit' and 'run' mode.  
Now there is 'Dev Mode' and 'User Mode'.

<details>
<summary>Other changes</summary>

- Cmd has now vertical scroll.
- Added an icon.
</details>

<details>
<summary>Bug Fixes</summary>

- Console crashes if a text box is empty and the user pressed 'enter'.
- User can write before console's boot.
</details>



***



## 0.4.1
- Added Death Panels.  
- Updated Font.


## 0.4.0
The Console is now Open Source.  
Version Updates were stated from here.