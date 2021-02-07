# Lua Scripting Mod User Manual (EN)
## Introduction

This mod provides the ability to create and run Lua scripts in game without any compilation process with multiplayer support allowing you to create much more complex machines. Scripts can only control local player machine; they do not affect the level or other players machines in any way.

Big thanks to the authors of [UniLua](https://github.com/xebecnan/UniLua).

## Useful Links

- [Lua 5.2 Reference Manual.](https://www.lua.org/manual/5.2/)
- [Unity – Manual: Order of execution for event functions.](https://docs.unity3d.com/Manual/ExecutionOrder.html)
- [UnityEngine.GUI.](https://docs.unity3d.com/ru/current/ScriptReference/GUI.html)
- [Unity – Scripting API: Vector4.](https://docs.unity3d.com/ScriptReference/Vector4.html)
- [Unity – Scripting API: Rect.](https://docs.unity3d.com/ScriptReference/Rect.html)
- [Unity – Scripting API: Input.](https://docs.unity3d.com/ScriptReference/Input.html)
- [Unity – Scripting API: Physics.](https://docs.unity3d.com/ScriptReference/Physics.html)

## What exactly does mod do?

- When you load a machine or create a new one mod will automatically load it's LuaRoot files if it has any. Otherwise, it will create a new LuaRoot inside current machine.
- LuaRoot is a directory where all Lua files and folders are stored. You can access this directoruy by pressing `Open LuaRoot Folder` in mod menu.
- When you run the simulation mod will run the script `main.lua` and if everything started without critical errors mod will save LuaRoot into current machine.
- When you save your machine, LuaRoot will also be included into a save file. You also can save LuaRoot manually by pressing `Save LuaRoot manually`.
- Machine script contains all base unity callbacks. There are short descriptions for all of them inside the default script file or down below.

## Quick Summary of the Mod

- There are main callbacks: `play`, `update`, `late_update`, `fixed_update` and `on_gui`. Each has its own purpose. See [Unity Scripting API](https://docs.unity3d.com/Manual/ExecutionOrder.html) about them.
  - `play` called on simulation start. Mostly useless, but can be used for adding chat listeners.
  - `update` called each frame update. Used to get [player input](#Input).
  - `late_update` called after frame update.
  - `fixed_update` called fixed times per second. Used for physics and so. Put all your cool code here.
  - `on_gui` called only to draw [GUI](#graphical_user_interface) on screen.
- Key emulation is provided by [key emulator](#key-emulator), it can be started, stopped or just clicked:
```lua
local some_key_emulator = machine.new_key_emulator('c')
some_key_emulator.start()
some_key_emulator.stop()
some_key_emulator.click()
```
* Slider values can be changed by creating a new [`reference controller`](#refs-controller). Reference controller controls all blocks with same reference key.
1. Assign reference key to the block. In this case we are using wheels. So, don`t forget to enable automatic mode as we are changing wheels speed, not forcing them to spin. Let`s call them `rotor`.

![Assign reference key to the block.](https://i.imgur.com/woPp6Tk.png)

2. Find out mapper type key name of the slider you are changing. In our case it is called `speed`.

![Find out mapper type key name of the slider you are changing.](https://i.imgur.com/8dZKDDo.png)

3. Create a new [`reference controller`](#refs-controller) and set the speed.
```lua
local rotor = machine.get_refs_control('rotor')
rotor.set_slider('speed', 0.5)
```

* Adjusting steering angles can be done by creating a new [`reference controller`](#refs-controller) (or using existing) as shown above and setting desired angle.
```lua
local hinge = machine.get_refs_control('hinge')
hinge.set_steering(45)
```

* Block position, rotation, velocity and other information can be obtained by creating a new [`block info`](#block-info).
```lua
local machine_info = machine.get_machine_info()
local starting_block = machine_info.get_block_info(0)
local position = starting_block.position()
```
It is also possible to get information about other players blocks and machines.
```lua
for i = 0, players.count() do
	local other_player_mi = machine.get_machine_info(i)
	launch_rocket_at(other_player_mi.get_block_info(0).position())
end
```
* Raycasting may be done using [`physics`](#physics).
```lua
local raycast_start = vector.add(starting_block.position(), vector.multiply(starting_block.up(), -0.5))
local raycast_direction = vector.multiply(starting_block.up(), -1)
local raycast_hit = physics.raycast(raycast_start, raycast_direction) 
```

* Near colliders can be found by using sphere overlapping using [`physics`](#physics).
```lua
local colliders = physics.overlap_sphere(starting_block.position(), 5)
for i in pairs(colliders) do
	print(colliders[i].is_block)
end
```

* Debug lines can be drawn using [`lines`](#lines) library.
```lua
local line = lines.new_line_renderer()
line.set_points(vector.new(0, 0, 0), vector.new(10, 10, 10))
```

* Chat messages can be handled by creating a new [`chat listener`](#chat). Don`t forget that you must add listener only after declaring callback function.
```lua
local function on_chat(sender, text)
	print(sender .. ' just said ' .. text)
end

chat.add_listener(on_chat)
```
Write your own chat messages with rich text without any nickname prefix.
```lua
chat.set_visible(true)

chat.write_local('<color=\"red\">Only you can see this!</color>')
chat.write_team('<color=\"red\">Only your team can see this!</color>')
chat.write_global('<color=\"green\">Hello, everyone!</color>')
```
* I`ll be very happy to add new suggested features!

## Lua Tables

There is no such thing in this Lua interpreter used in mod as object-oriented programming, but there are tables! Tables allows to store values or even functions, so they are used as objects. However, remember: there are no references, only new tables every time (reference support WIP).

### Rectangle

Created by [rectangle library](#rectangle-1) using `rect.new(...)`

| **field**  | **type** |
| ---------- | -------- |
| **x**      | `int`     |
| **y**      | `int`     |
| **width**  | `int`     |
| **height** | `int`     |

### Vector

Created by [vector library](#vector-1) using `vector.new(...)`

| **field** | **type** |
| --------- | -------- |
| **x**     | `number`   |
| **y**     | `number`   |
| **z**     | `number`   |
| **w**     | `number`   |

### Key Emulator

Created by [machine](#machine) library using `machine.new_key_emulator(...)`.

| **field**  | **type**                            |
| ---------- | ----------------------------------- |
| **start**  | _function_ (no args; `void`)            |
| **stop**   | _function_ (no args; `void`)            |
| **click**  | _function_ (no args; `void`)            |
| **active** | _function_ (no args; returns `boolean`) |

### Refs Controller

Created by [machine](#machine) library using `machine.new_refs_control(...)`.

| **field**         | **type**                                                |
| ----------------- | ------------------------------------------------------- |
| **set\_slider**   | _function_ (args: `string` mapper\_key, `number` value; `void`) |
| **set\_steering** | _function_ (args: `number` angle; `void`)                     |

### Block Info

Created by [machine info](#machine-info) using `machine.get_block_info(...)`.

| **field**             | **type**                                                                                                    |
| --------------------- | ----------------------------------------------------------------------------------------------------------- |
| **position**          | _function_ (no args; returns [`vector`](#vector)) |
| **forward**           | _function_ (no args; returns [`vector`](#vector)) |
| **right**             | _function_ (no args; returns [`vector`](#vector)) |
| **up**                | _function_ (no args; returns [`vector`](#vector)) |
| **rotation**          | _function_ (no args; returns [`vector`](#vector)) |
| **being\_vacuumed**   | _function_ (no args; returns `boolean`)                                                                         |
| **id**                | _function_ (no args; returns `int`)                                                                              |
| **build\_index**      | _function_ (no args; returns `int`)                                                                              |
| **health**            | _function_ (no args; returns `number`)                                                                          |
| **burning**           | _function_ (no args; returns `boolean`)                                                                         |
| **flipped**           | _function_ (no args; returns `boolean`)                                                                         |
| **frozen**            | _function_ (no args; returns `boolean`)                                                                         |
| **in\_wind**          | _function_ (no args; returns `boolean`)                                                                         |
| **destroyed**         | _function_ (no args; returns `boolean`)                                                                         |
| **zero\_g**           | _function_ (no args; returns `boolean`)                                                                         |
| **original\_mass**    | _function_ (no args; returns `number`)                                                                          |
| **scale**             | _function_ (no args; returns [`vector`](#vector)) |
| **velocity**          | _function_ (no args; returns [`vector`](#vector)) |
| **angular\_velocity** | _function_ (no args; returns [`vector`](#vector)) |

### Machine Info

Created by [machine](#machine) using `machine.get_machine_info(...)`.

| **field**                                                       | **type**                                                                                                                                                         |
| --------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **get\_block\_info** _(local machine only)_                       | _function_ (args: `string` ref\_key, `int` index\_of\_all _(optional)_; returns [`block info`](#block-info)) |
| **get\_block\_info** _(both local and another player\`s machine)_ | _function_ (args: `int` build\_index _(optional)_; returns [`block info`](#block-info))                    |
| **block\_count**                                                | _function_ (no args; returns `int`)                                                                                                                                   |
| **cluster\_count**                                              | _function_ (no args; returns `int`)                                                                                                                                   |
| **center**                                                      | _function_ (no args; returns [`vector`](#vector))                                                      |
| **mass**                                                        | _function_ (no args; returns `number`)                                                                                                                               |
| **middle**                                                      | _function_ (no args; returns [`vector`](#vector))                                                      |
| **name**                                                        | _function_ (no args; returns `string`)                                                                                                                               |
| **player\_id**                                                  | _function_ (no args; returns `int`)                                                                                                                                   |
| **position**                                                    | _function_ (no args; returns [`vector`](#vector))                                                      |
| **rotation**                                                    | _function_ (no args; returns [`vector`](#vector))                                                      |
| **velocity**                                                    | _function_ (no args; returns [`vector`](#vector))                                                      |
| **angular\_velocity**                                           | _function_ (no args; returns [`vector`](#vector))                                                      |
| **size**                                                        | _function_ (no args; returns [`vector`](#vector))                                                      |
| **unbreakable**                                                 | _function_ (no args; returns `boolean`)                                                                                                                              |
| **infinite\_ammo**                                              | _function_ (no args; returns `boolean`)                                                                                                                              |
| **is\_dragging\_blocks**                                        | _function_ (no args; returns `boolean`)                                                                                                                              |
| **team**                                                        | _function_ (no args; returns `int`)                                                                                                                                  |

### Raycast Hit

Created by [physics](#physics) using `physics.raycast(...)`.

| **field**            | **type**                                                                                                            |
| -------------------- | ------------------------------------------------------------------------------------------------------------------- |
| **distance**         | `number`                                                                                                              |
| **point**            | [`vector`](#vector)                                     |
| **normal**           | [`vector`](#vector)                                     |
| **is\_block**        | `boolean`                                                                                                             |
| **get\_block\_info** | _function_ (no args; returns [`block info`](#block-info)) |

### Collider

Created by [physics](#physics) using `physics.overlap_sphere(...)`.

| **field**            | **type**                                                                                                            |
| -------------------- | ------------------------------------------------------------------------------------------------------------------- |
| **is\_block**        | `boolean`                                                                                                             |
| **get\_block\_info** | _function_ (no args; returns [`block info`](#block-info)) |

### Line Renderer (WIP)

Created by [lines](#lines) library using `lines.new_line_renderer()`.

| **field**       | **type**                                                                                                                                                                                    |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **set\_points** | _function_ ([`vector`](#vector) start, [`vector`](#vector) end; `void`) |
| **set\_width**  | _function_ (`number` start\_size, `number` end\_size; `void`)                                                                                                                                       |
| **set\_color**  | _function_ ([`vector`](#vector) color; `void`)                                                                                      |

## Mod libraries

Warning! Every time when a function returns table it creates a **new** table, not returns a reference to a table. It means that you shouldn`t create big tables such as [`block info`](#block-info) in `fixed_update` loop. Instead, create [`block info`](#block-info) at the top of script or in `play` callback. However, it isn`t necessery, just be careful.

### Rectangle
`rect`

Used by GUI library.

| **function** | **arguments**                                                                   | **return values**                                                                     |
| ------------ | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| **new**      | `int` x _(optional)_, `int` y _(optional)_, `int` width _(optional)_, `int` height _(optional)_ | [`rectangle`](#rectangle) |

### Graphical user interface
`gui`

Mod GUI library is based on UnityEngine.GUI class except for some functions where arguments were changed. See Unity Scripting API about GUI in [Useful Links.](#useful-links)

| **function**                              | **arguments**                                                                                                                                                                                                                                                                                      | **return values**                                                                     |
| ----------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| **label**                                 | [`rectangle`](#rectangle) position, `string` text                                                                                                                                                                                        |                                                                                       |
| **button**                                | [`rectangle`](#rectangle) position, `string` text                                                                                                                                                                                        | `boolean`                                                                               |
| **begin\_group**                          | [`rectangle`](#rectangle) position                                                                                                                                                                                                     |                                                                                       |
| **begin\_scroll\_view**                   | [`rectangle`](#rectangle) position, [`vector`](#vector) scroll\_position, [`rectangle`](#rectangle) view\_rect |                                                                                       |
| **box**                                   | [`rectangle`](#rectangle) position, `string` text                                                                                                                                                                                        |                                                                                       |
| **bring\_window\_to\_front**              | `int` window\_id                                                                                                                                                                                                                                                                                     |                                                                                       |
| **bring\_window\_to\_back**               | `int` window\_id                                                                                                                                                                                                                                                                                     |                                                                                       |
| **drag\_window**                          |                                                                                                                                                                                                                                                                                                    |                                                                                       |
| **end\_group**                            |                                                                                                                                                                                                                                                                                                    |                                                                                       |
| **end\_scroll\_view**                     |                                                                                                                                                                                                                                                                                                    |                                                                                       |
| **focus\_control**                        | `string` name                                                                                                                                                                                                                                                                                        |                                                                                       |
| **focus\_window**                         | `string` name                                                                                                                                                                                                                                                                                        |                                                                                       |
| **get\_name\_of\_focused\_control**       |                                                                                                                                                                                                                                                                                                    | `string`                                                                                |
| **horizontal\_scrollbar**                 | [`rectangle`](#rectangle) position, `number` value, `number` size, `number` left\_value, `number` right\_value                                                                                                                                 | `number`                                                                                |
| **horizontal\_slider**                    | [`rectangle`](#rectangle) position, `number` value, `number` left\_value, `number` right\_value                                                                                                                                              | `number`                                                                                |
| **modal\_window (arguments are changed)** | `int` id, [`rectangle`](#rectangle) client\_rect, `string` text, _function_ (args: `int` window\_id; `void`)                                                                                                                                     | [`rectangle`](#rectangle) |
| **password\_field**                       | [`rectangle`](#rectangle) position, `string` password, `char` mask                                                                                                                                                                         | `string`                                                                                |
| **repeat\_button**                        | [`rectangle`](#rectangle) position, `string` text                                                                                                                                                                                        | `boolean`                                                                               |
| **scroll\_to**                            | [`rectangle`](#rectangle) position                                                                                                                                                                                                     |                                                                                       |
| **selection\_grid**                       | [`rectangle`](#rectangle) position, `int` selected, `string` array texts, `int` \x_count                                                                                                                                             | `int`                                                                               |
| **set\_next\_control\_name**              | `string` name                                                                                                                                                                                                                                                                                        |                                                                                       |
| **text\_area**                            | [`rectangle`](#rectangle) position, `string` text                                                                                                                                                                                        | `string`                                                                                |
| **text\_field**                           | [`rectangle`](#rectangle) position, `string` text                                                                                                                                                                                        | `string`                                                                                |
| **unfocus\_window**                       |                                                                                                                                                                                                                                                                                                    |                                                                                       |
| **vertical\_scrollbar**                   | [`rectangle`](#rectangle) position, `number` value, `number` size, `number` top\_value, `number` buttom\_value                                                                                                                                 | `number`                                                                                |
| **vertical\_slider**                      | [`rectangle`](#rectangle) position, `number` value, `number` top\_value, `number` buttom\_value                                                                                                                                              | `number`                                                                                |
| **window (arguments are changed)**        | `int` window\_id, [`rectangle`](#rectangle) client\_rect, `string` title, _function_ (args: `int` window\_id; `void`)                                                                                                                            | [`rectangle`](#rectangle) |

### Vector
`vector`

Basic Vector4 library based on UnityEngine.Vector4. See Unity Scripting API about Vector4 in [Useful Links](#useful-links).

| **function**        | **arguments**                                                                                                                                                                                                | **return values**                                                                                                                                               |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **new**             | `number`  _(optional)_, `number`  _(optional)_, `number`  _(optional)_, `number`  _(optional)_                                                                                                                                       | [`vector`](#vector)                                                                                 |
| **distance**        | [`vector`](#vector) a, [`vector`](#vector) b                                         | `number`                                                                                                                                                          |
| **dot**             | [`vector`](#vector) a, [`vector`](#vector) b                                         | `number`                                                                                                                                                          |
| **lerp**            | [`vector`](#vector) a, [`vector`](#vector) b, `number` t                               | [`vector`](#vector)                                                                                 |
| **lerp\_unclamped** | [`vector`](#vector) a, [`vector`](#vector) b, `number` t                               | [`vector`](#vector)                                                                                 |
| **magnitude**       | [`vector`](#vector) a                                                                                                                            | `number`                                                                                                                                                          |
| **max**             | [`vector`](#vector) lhs, [`vector`](#vector) rhs                                     | [`vector`](#vector)                                                                                 |
| **min**             | [`vector`](#vector) lhs, [`vector`](#vector) rhs                                     | [`vector`](#vector)                                                                                 |
| **move\_towards**   | [`vector`](#vector) current, [`vector`](#vector) target, `number` max\_distance\_delta | [`vector`](#vector)                                                                                 |
| **normalize**       | [`vector`](#vector) a                                                                                                                            | [`vector`](#vector)                                                                                 |
| **project**         | [`vector`](#vector) a, [`vector`](#vector)  b                                        | [`vector`](#vector) [`vector`](#vector) |
| **scale**           | [`vector`](#vector) a, [`vector`](#vector)  b                                        | [`vector`](#vector)                                                                                 |
| **add**             | [`vector`](#vector) a, [`vector`](#vector)  b                                        | [`vector`](#vector)                                                                                 |
| **subtract**        | [`vector`](#vector) a, [`vector`](#vector)  b                                        | [`vector`](#vector)                                                                                 |
| **negative**        | [`vector`](#vector) a                                                                                                                            | [`vector`](#vector)                                                                                 |
| **multiply**        | [`vector`](#vector) a, `number` b                                                                                                                  | [`vector`](#vector)                                                                                 |
| **equals**          | [`vector`](#vector) a, [`vector`](#vector)  b                                        | `boolean`                                                                                                                                                         |
| **look\_rotation**  | [`vector`](#vector) a                                                                                                                            | [`vector`](#vector)                                                                                 |

### Machine
`machine`

Full control of local active machine.

| **function**           | **arguments**    | **return values**                                                                                 |
| ---------------------- | ---------------- | ------------------------------------------------------------------------------------------------- |
| **new\_key\_emulator** | `string` key\_code | table ([`key emulator`]())    |
| **get\_refs\_control** | `string` ref\_key  | table ([`refs controller`](#refs-controller)) |
| **get\_machine\_info** |                  | table ([`machine info`](#machine-info))       |
| **get\_machine\_info** | `string` nickname  | table ([`machine info`](#machine-info))       |
| **get\_machine\_info** | `int` player\_id   | table ([`machine info`](#machine-info))       |

### Input
`input`

Direct input from player. See Unity Scripting API about Input in [Useful Links](#useful-links).

| **function**                   | **arguments**     | **return values**                                                               |
| ------------------------------ | ----------------- | ------------------------------------------------------------------------------- |
| **mouse\_screen\_position**    |                   | [`vector`](#vector) |
| **mouse\_raycast\_hit\_point** |                   | [`vector`](#vector) |
| **get\_axis**                  | `string` axis       | `number`                                                                          |
| **get\_axis\_raw**             | `string` axis       | `number`                                                                          |
| **get\_key**                   | `string` key\_code  | `boolean`                                                                         |
| **get\_key\_down**             | `string` key\_code  | `boolean`                                                                         |
| **get\_mouse\_button**         | `int` mouse\_button | `boolean`                                                                         |
| **get\_mmouse\_button\_down**   | `int` mouse\_button | `boolean`                                                                         |
| **get\_mmouse\_button\_up**     | `int` mouse\_button | `boolean`                                                                         |
| **any\_key**                   |                   | `boolean`                                                                         |
| **any\_key\_down**             |                   | `boolean`                                                                         |

### Cursor
`cursor`

| **function**   | **arguments** | **return values** |
| -------------- | ------------- | ----------------- |
| **set\_state** | `boolean` state |                   |

### Physics
`physics`

Physics helper functions. See Unity Scripting API about Physics in [Useful Links](#useful-links).

| **function**        | **arguments**                                                                                                                                                                     | **return values**                                                                         |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| **raycast**         | [`vector`](#vector) origin, [`vector`](#vector) direction | [`raycast hit`](#raycast-hit) |
| **overlap\_sphere** | [`vector`](#vector) origin, `number` radius                                                                             | [`collider`](#collider) array       |
| **gravity**         |                                                                                                                                                                                   | [`vector`](#vector)           |

### Players
`players`

Players info.

| **function** | **arguments** | **return values** |
| ------------ | ------------- | ----------------- |
| **count**    |               | `int`           |

### Lines
`lines`

Drawing 3D lines (only for local client).

| **function**            | **arguments** | **return values**                                                                                   |
| ----------------------- | ------------- | --------------------------------------------------------------------------------------------------- |
| **new\_line\_renderer** |               | [`line renderer`](#line-renderer-wip) |

### Screen
`screen`

Screen info.

| **function**   | **arguments** | **return values** |
| -------------- | ------------- | ----------------- |
| **width**      |               | `number`            |
| **height**     |               | `number`            |
| **fullscreen** |               | `boolean`           |
| **dpi**        |               | `number`            |

### Chat
`chat`

Handling chat messages.

| **function**      | **arguments**                                     | **return values** |
| ----------------- | ------------------------------------------------- | ----------------- |
| **add\_listener** | _function_ (args: `string` sender, `string` text; `void`) |                   |
| **set\_visible**  | `boolean` state                                     |                   |
| **write\_local**  | `string` text                                       |                   |
| **write\_team**   | `string` text                                       |                   |
| **write\_global** | `string` text                                       |                   |
| **clear**         |                                                   |                   |