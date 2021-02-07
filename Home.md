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

- When you load a machine or create a new one mod will automatically load it`s LuaRoot files if it has them. Otherwise, it will create a new LuaRoot inside this machine.
- LuaRoot is a folder where all Lua files and directories are stored. You can access this folder by pressing &quot;Open LuaRoot Folder&quot; in mod menu.
- When you run the simulation of your machine mod will run the script called &quot;main.lua&quot; and if everything started without critical errors then mod will save LuaRoot into machine.
- When you save your machine, this saved data will also be included into a save file. You also can save LuaRoot manually by pressing &quot;Save LuaRoot manually&quot;.
- Machine script contains all base unity calls. There are short descriptions for all of them inside the default script file.

## Quick Summary of the Mod

- There are main callbacks: `play`, `update`, `late_update`, `fixed_update` and `on_gui`. Each has its own purpose. See [Unity Scripting API](https://docs.unity3d.com/Manual/ExecutionOrder.html) about them.
  - `play` called on simulation start. Mostly useless, but can be used for adding chat listeners.
  - `update` called each frame update. Used to get [player input](#Input).
  - `late_update` called after frame update.
  - `fixed_update` called fixed times per second. Used for physics and so. Put all your cool code here.
  - `on_gui` called only to draw [GUI](#graphical_user_interface) on screen.
- You can emulate keys by creating a new [key emulator](#_Key_Emulator): ![](RackMultipart20210207-4-zhr3q_html_e51ae4b081db927f.gif)Starting and stopping emulation by: ![](RackMultipart20210207-4-zhr3q_html_65ffe7de0f0323fe.gif)Or just run it one time: ![](RackMultipart20210207-4-zhr3q_html_efdb4b9460eb1a30.gif)
- You can change slider values by creating new [reference controller](#_Refs_Controller). Firstly, you need to assign reference keys to blocks in block mapper. Don&#39;t forget to enable automatic mode because you are just changing speed, not forcing wheel to spin. ![](RackMultipart20210207-4-zhr3q_html_a4b7cbab96267df.png)
 Create [reference controller](#_Refs_Controller): ![](RackMultipart20210207-4-zhr3q_html_c20de3b8201aa3f0.gif) Find how your slider is called, you can find its name by both enabling mod menu (Ctrl+L) and opening block mapper: ![](RackMultipart20210207-4-zhr3q_html_e3e06eb1787b70b6.png)Here we have &quot;Speed&quot; slider called &quot;speed&quot;. It is necessary because &quot;Power&quot; may be called &quot;strength&quot;.
 So begin changing slider values somewhere: ![](RackMultipart20210207-4-zhr3q_html_8110028fc74777b1.gif)
- You can [set angle on steering wheels or hinges](#_Refs_Controller) like slider values: ![](RackMultipart20210207-4-zhr3q_html_5f70cbf12f2e1106.gif)
- You can get block position by getting [block info](#_Block_Info) by reference key. [Block info](#_Block_Info) is given by [machine info](#_Machine_Info), not just by [machine](#_Machine) because you can get machine info of other players machines. ![](RackMultipart20210207-4-zhr3q_html_c1ecead845704d7a.gif)

Other player machine info:
 ![](RackMultipart20210207-4-zhr3q_html_f6845f50bad6ed74.gif)

- You can [cast rays](#_Physics): ![](RackMultipart20210207-4-zhr3q_html_44140d3249e25047.gif)
- You can get all [colliders](#_Collider) in specified radius: ![](RackMultipart20210207-4-zhr3q_html_681e02e83a04987c.gif)
- Draw lines: ![](RackMultipart20210207-4-zhr3q_html_ef273ecd902d60f9.gif)
- Handle chat messages: ![](RackMultipart20210207-4-zhr3q_html_ca3f6b06ed1d6c30.gif)Write your own colored messages: ![](RackMultipart20210207-4-zhr3q_html_9dea0b00e728944b.gif)
- I`ll be happy to add suggested features!

## Lua Tables

There is no such thing in this Lua interpreter used in mod as object-oriented programming, but there are tables! Tables allows to store values or even functions, so they are used as objects. However, remember: there are no references, only new tables every time (reference support WIP).

### Rectangle

Created by [rectangle library](#rectangle-1) using `rect.new()`

| **field**  | **type** |
| ---------- | -------- |
| **x**      | `int`     |
| **y**      | `int`     |
| **width**  | `int`     |
| **height** | `int`     |

### Vector

Created by [vector library](#vector-1) using `vector.new()`

| **field** | **type** |
| --------- | -------- |
| **x**     | `number`   |
| **y**     | `number`   |
| **z**     | `number`   |
| **w**     | `number`   |

### Key Emulator

| **field**  | **type**                            |
| ---------- | ----------------------------------- |
| **start**  | _function_ (no args; `void`)            |
| **stop**   | _function_ (no args; `void`)            |
| **click**  | _function_ (no args; `void`)            |
| **active** | _function_ (no args; returns `boolean`) |

### Refs Controller

| **field**         | **type**                                                |
| ----------------- | ------------------------------------------------------- |
| **set\_slider**   | _function_ (args: `string` mapper\_key, `number` value; `void`) |
| **set\_steering** | _function_ (args: `number` angle; `void`)                     |

### Block Info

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

| **field**            | **type**                                                                                                            |
| -------------------- | ------------------------------------------------------------------------------------------------------------------- |
| **distance**         | `number`                                                                                                              |
| **point**            | [`vector`](#vector)                                     |
| **normal**           | [`vector`](#vector)                                     |
| **is\_block**        | `boolean`                                                                                                             |
| **get\_block\_info** | _function_ (no args; returns [`block info`](#block-info)) |

### Collider

| **field**            | **type**                                                                                                            |
| -------------------- | ------------------------------------------------------------------------------------------------------------------- |
| **is\_block**        | `boolean`                                                                                                             |
| **get\_block\_info** | _function_ (no args; returns [`block info`](#block-info)) |

### Line Renderer (WIP)

| **field**       | **type**                                                                                                                                                                                    |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **set\_points** | _function_ ([`vector`](#vector) start, [`vector`](#vector) end; `void`) |
| **set\_width**  | _function_ (`number` start\_size, `number` end\_size; `void`)                                                                                                                                       |
| **set\_color**  | _function_ ([`vector`](#vector) color; `void`)                                                                                      |

## Mod libraries

Functions from UnityEngine were renamed in order to follow Lua style and make code cleaner and prettier. Basically: &quot;GUI.DragWindow()&quot;changes to &quot;gui.drag\_window()&quot;.

Warning! Every time when a function returns table it creates a **new** table, not returns a reference to a table, so don&#39;t get big tables such as machineinfo in update loop as these tables uses functions to get values, not stores values itself.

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