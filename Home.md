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
  - `on_gui` called only to draw [GUI](#Graphical_user_interface) on screen.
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

| **field**  | **type** |
| ---------- | -------- |
| **x**      | int      |
| **y**      | int      |
| **width**  | int      |
| **height** | int      |

### Vector

| **field** | **type** |
| --------- | -------- |
| **x**     | number   |
| **y**     | number   |
| **z**     | number   |
| **w**     | number   |

### Key Emulator

| **field**  | **type**                            |
| ---------- | ----------------------------------- |
| **start**  | function (no args; void)            |
| **stop**   | function (no args; void)            |
| **click**  | function (no args; void)            |
| **active** | function (no args; returns boolean) |

### Refs Controller

| **field**         | **type**                                                |
| ----------------- | ------------------------------------------------------- |
| **set\_slider**   | function (args: string mapper\_key, number value; void) |
| **set\_steering** | function (args: number angle; void)                     |

### Block Info

| **field**             | **type**                                                                                                    |
| --------------------- | ----------------------------------------------------------------------------------------------------------- |
| **position**          | function (no args; returns table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector))) |
| **forward**           | function (no args; returns table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector))) |
| **right**             | function (no args; returns table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector))) |
| **up**                | function (no args; returns table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector))) |
| **rotation**          | function (no args; returns table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector))) |
| **being\_vacuumed**   | function (no args; returns boolean)                                                                         |
| **id**                | function (no args; returns int)                                                                             |
| **build\_index**      | function (no args; returns int)                                                                             |
| **health**            | function (no args; returns number)                                                                          |
| **burning**           | function (no args; returns boolean)                                                                         |
| **flipped**           | function (no args; returns boolean)                                                                         |
| **frozen**            | function (no args; returns boolean)                                                                         |
| **in\_wind**          | function (no args; returns boolean)                                                                         |
| **destroyed**         | function (no args; returns boolean)                                                                         |
| **zero\_g**           | function (no args; returns boolean)                                                                         |
| **original\_mass**    | function (no args; returns number)                                                                          |
| **scale**             | function (no args; returns table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector))) |
| **velocity**          | function (no args; returns table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector))) |
| **angular\_velocity** | function (no args; returns table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector))) |

### Machine Info

| **field**                                                       | **type**                                                                                                                                                         |
| --------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **get\_block\_info (local machine only)**                       | function (args: string ref\_key, int index\_of\_all (optional); returns table ([block info](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Block_Info))) |
| **get\_block\_info (both local and another player\`s machine)** | function (args: int build\_index (optional); returns table ([block info](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Block_Info)))                    |
| **block\_count**                                                | function (no args; returns int)                                                                                                                                  |
| **cluster\_count**                                              | function (no args; returns int)                                                                                                                                  |
| **center**                                                      | function (no args; returns table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)))                                                      |
| **mass**                                                        | function (no args; returns number)                                                                                                                               |
| **middle**                                                      | function (no args; returns table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)))                                                      |
| **name**                                                        | function (no args; returns string)                                                                                                                               |
| **player\_id**                                                  | function (no args; returns int)                                                                                                                                  |
| **position**                                                    | function (no args; returns table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)))                                                      |
| **rotation**                                                    | function (no args; returns table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)))                                                      |
| **velocity**                                                    | function (no args; returns table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)))                                                      |
| **angular\_velocity**                                           | function (no args; returns table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)))                                                      |
| **size**                                                        | function (no args; returns table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)))                                                      |
| **unbreakable**                                                 | function (no args; returns boolean)                                                                                                                              |
| **infinite\_ammo**                                              | function (no args; returns boolean)                                                                                                                              |
| **is\_dragging\_blocks**                                        | function (no args; returns boolean)                                                                                                                              |
| **team**                                                        | function (no args; returns int)                                                                                                                                  |

### Raycast Hit

| **field**            | **type**                                                                                                            |
| -------------------- | ------------------------------------------------------------------------------------------------------------------- |
| **distance**         | number                                                                                                              |
| **point**            | table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector))                                     |
| **normal**           | table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector))                                     |
| **is\_block**        | boolean                                                                                                             |
| **get\_block\_info** | function (no args; returns table ([block info](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Block_Info))) |

### Collider

| **field**            | **type**                                                                                                            |
| -------------------- | ------------------------------------------------------------------------------------------------------------------- |
| **is\_block**        | boolean                                                                                                             |
| **get\_block\_info** | function (no args; returns table ([block info](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Block_Info))) |

### Line Renderer (WIP)

| **field**       | **type**                                                                                                                                                                                    |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **set\_points** | function (table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)) start, table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)) end; void) |
| **set\_width**  | function (number start\_size, number end\_size; void)                                                                                                                                       |
| **set\_color**  | function (table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)) color; void)                                                                                      |

## Mod libraries

Functions from UnityEngine were renamed in order to follow Lua style and make code cleaner and prettier. Basically: &quot;GUI.DragWindow()&quot;changes to &quot;gui.drag\_window()&quot;.

Warning! Every time when a function returns table it creates a **new** table, not returns a reference to a table, so don&#39;t get big tables such as machineinfo in update loop as these tables uses functions to get values, not stores values itself.

### Rectangle

rect

Used by GUI library.

| **function** | **arguments**                                                                   | **return values**                                                                     |
| ------------ | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| **new**      | int x (optional), int y (optional), int width (optional), int height (optional) | table ([rectangle](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Rectangle)) |

### Graphical user interface

gui

Mod GUI library is based on UnityEngine.GUI class except for some functions where arguments were changed. See Unity Scripting API about GUI in [Useful Links.](#_USEful_links)

| **function**                              | **arguments**                                                                                                                                                                                                                                                                                      | **return values**                                                                     |
| ----------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| **label**                                 | table ([rectangle](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Rectangle)) position, string text                                                                                                                                                                                        |                                                                                       |
| **button**                                | table ([rectangle](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Rectangle)) position, string text                                                                                                                                                                                        | boolean                                                                               |
| **begin\_group**                          | table ([rectangle](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Rectangle)) position                                                                                                                                                                                                     |                                                                                       |
| **begin\_scroll\_view**                   | table ([rectangle](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Rectangle)) position, table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)) scroll\_position, table ([rectangle](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Rectangle)) view\_rect |                                                                                       |
| **box**                                   | table ([rectangle](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Rectangle)) position, string text                                                                                                                                                                                        |                                                                                       |
| **bring\_window\_to\_front**              | int window\_id                                                                                                                                                                                                                                                                                     |                                                                                       |
| **bring\_window\_to\_back**               | int window\_id                                                                                                                                                                                                                                                                                     |                                                                                       |
| **drag\_window**                          |                                                                                                                                                                                                                                                                                                    |                                                                                       |
| **end\_group**                            |                                                                                                                                                                                                                                                                                                    |                                                                                       |
| **end\_scroll\_view**                     |                                                                                                                                                                                                                                                                                                    |                                                                                       |
| **focus\_control**                        | string name                                                                                                                                                                                                                                                                                        |                                                                                       |
| **focus\_window**                         | string name                                                                                                                                                                                                                                                                                        |                                                                                       |
| **get\_name\_of\_focused\_control**       |                                                                                                                                                                                                                                                                                                    | string                                                                                |
| **horizontal\_scrollbar**                 | table ([rectangle](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Rectangle)) position, number value, number size, number left\_value, number right\_value                                                                                                                                 | number                                                                                |
| **horizontal\_slider**                    | table ([rectangle](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Rectangle)) position, number value, number left\_value, number right\_value                                                                                                                                              | number                                                                                |
| **modal\_window (arguments are changed)** | int id, table ([rectangle](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Rectangle)) client\_rect, string text, function (args: int window\_id; void)                                                                                                                                     | table ([rectangle](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Rectangle)) |
| **password\_field**                       | table ([rectangle](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Rectangle)) position, string password, char mask                                                                                                                                                                         | string                                                                                |
| **repeat\_button**                        | table ([rectangle](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Rectangle)) position, string text                                                                                                                                                                                        | boolean                                                                               |
| **scroll\_to**                            | table ([rectangle](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Rectangle)) position                                                                                                                                                                                                     |                                                                                       |
| **selection\_grid**                       | table ([rectangle](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Rectangle)) position, int selected, table (string array) texts, int x\_count                                                                                                                                             | integer                                                                               |
| **set\_next\_control\_name**              | string name                                                                                                                                                                                                                                                                                        |                                                                                       |
| **text\_area**                            | table ([rectangle](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Rectangle)) position, string text                                                                                                                                                                                        | string                                                                                |
| **text\_field**                           | table ([rectangle](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Rectangle)) position, string text                                                                                                                                                                                        | string                                                                                |
| **unfocus\_window**                       |                                                                                                                                                                                                                                                                                                    |                                                                                       |
| **vertical\_scrollbar**                   | table ([rectangle](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Rectangle)) position, number value, number size, number top\_value, number buttom\_value                                                                                                                                 | number                                                                                |
| **vertical\_slider**                      | table ([rectangle](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Rectangle)) position, number value, number top\_value, number buttom\_value                                                                                                                                              | number                                                                                |
| **window (arguments are changed)**        | int window\_id, table ([rectangle](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Rectangle)) client\_rect, string title, function (args: int window\_id; void)                                                                                                                            | table ([rectangle](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Rectangle)) |

### Vector

vector

Basic Vector4 library based on UnityEngine.Vector4. See Unity Scripting API about Vector4 in [Useful Links](#_USEful_links).

| **function**        | **arguments**                                                                                                                                                                                                | **return values**                                                                                                                                               |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **new**             | int x (optional), int y (optional), int z (optional), int w (optional)                                                                                                                                       | table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector))                                                                                 |
| **distance**        | table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)) a, table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)) b                                         | number                                                                                                                                                          |
| **dot**             | table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)) a, table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)) b                                         | number                                                                                                                                                          |
| **lerp**            | table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)) a, table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)) b, number t                               | table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector))                                                                                 |
| **lerp\_unclamped** | table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)) a, table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)) b, number t                               | table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector))                                                                                 |
| **magnitude**       | table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)) a                                                                                                                            | number                                                                                                                                                          |
| **max**             | table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)) lhs, table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)) rhs                                     | table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector))                                                                                 |
| **min**             | table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)) lhs, table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)) rhs                                     | table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector))                                                                                 |
| **move\_towards**   | table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)) current, table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)) target, number max\_distance\_delta | table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector))                                                                                 |
| **normalize**       | table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)) a                                                                                                                            | table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector))                                                                                 |
| **project**         | table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)) a, table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector))  b                                        | table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)) table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)) |
| **scale**           | table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)) a, table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector))  b                                        | table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector))                                                                                 |
| **add**             | table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)) a, table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector))  b                                        | table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector))                                                                                 |
| **subtract**        | table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)) a, table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector))  b                                        | table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector))                                                                                 |
| **negative**        | table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)) a                                                                                                                            | table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector))                                                                                 |
| **multiply**        | table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)) a, number b                                                                                                                  | table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector))                                                                                 |
| **equals**          | table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)) a, table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector))  b                                        | boolean                                                                                                                                                         |
| **look\_rotation**  | table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)) a                                                                                                                            | table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector))                                                                                 |

### Machine

machine

Full control of local active machine.

| **function**           | **arguments**    | **return values**                                                                                 |
| ---------------------- | ---------------- | ------------------------------------------------------------------------------------------------- |
| **new\_key\_emulator** | string key\_code | table ([key emulator](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Refs_Controller))    |
| **get\_refs\_control** | string ref\_key  | table ([refs controller](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Refs_Controller)) |
| **get\_machine\_info** |                  | table ([machine info](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Machine_Info))       |
| **get\_machine\_info** | string nickname  | table ([machine info](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Machine_Info))       |
| **get\_machine\_info** | int player\_id   | table ([machine info](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Machine_Info))       |

### Input

input

Direct input from player. See Unity Scripting API about Input in [Useful Links](#_USEful_links).

| **function**                   | **arguments**     | **return values**                                                               |
| ------------------------------ | ----------------- | ------------------------------------------------------------------------------- |
| **mouse\_screen\_position**    |                   | table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)) |
| **mouse\_raycast\_hit\_point** |                   | table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)) |
| **get\_axis**                  | string axis       | number                                                                          |
| **get\_axis\_raw**             | string axis       | number                                                                          |
| **get\_key**                   | string key\_code  | boolean                                                                         |
| **get\_key\_down**             | string key\_code  | boolean                                                                         |
| **get\_mouse\_button**         | int mouse\_button | boolean                                                                         |
| **get\_mouse\_button\_down**   | int mouse\_button | boolean                                                                         |
| **get\_mouse\_button\_up**     | int mouse\_button | boolean                                                                         |
| **any\_key**                   |                   | boolean                                                                         |
| **any\_key\_down**             |                   | boolean                                                                         |

### Cursor

cursor

| **function**   | **arguments** | **return values** |
| -------------- | ------------- | ----------------- |
| **set\_state** | boolean state |                   |

### Physics

physics

Physics helper functions. See Unity Scripting API about Physics in [Useful Links](#_USEful_links).

| **function**        | **arguments**                                                                                                                                                                     | **return values**                                                                         |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| **raycast**         | table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)) origin, table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)) direction | table ([raycast hit](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Raycast_Hit)) |
| **overlap\_sphere** | table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector)) origin, number radius                                                                             | array ([collider](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Collider))       |
| **gravity**         |                                                                                                                                                                                   | table ([vector](file:///D:/Lua%20Scripting%20Mod%20User%20Manual.docx#_Vector))           |

### Players

players

Players info.

| **function** | **arguments** | **return values** |
| ------------ | ------------- | ----------------- |
| **count**    |               | integer           |

### Lines

lines

Drawing 3D lines (only for local client).

| **function**            | **arguments** | **return values**                                                                                   |
| ----------------------- | ------------- | --------------------------------------------------------------------------------------------------- |
| **new\_line\_renderer** |               | table ([line renderer](#line-renderer-wip)) |

### Screen

screen

Screen info.

| **function**   | **arguments** | **return values** |
| -------------- | ------------- | ----------------- |
| **width**      |               | number            |
| **height**     |               | number            |
| **fullscreen** |               | boolean           |
| **dpi**        |               | number            |

### Chat

chat

Handling chat messages.

| **function**      | **arguments**                                     | **return values** |
| ----------------- | ------------------------------------------------- | ----------------- |
| **add\_listener** | function (args: string sender, string text; void) |                   |
| **set\_visible**  | boolean state                                     |                   |
| **write\_local**  | string text                                       |                   |
| **write\_team**   | string text                                       |                   |
| **write\_global** | string text                                       |                   |
| **clear**         |                                                   |                   |