## Mod Version: `1.2.0`

# Lua Scripting Mod ユーザーマニュアル (JP)

## Table Of Contents

- [導入](#--)
- [便利なリンク](#------)
- [この Mod でできること](#--mod------)
- [この Mod の概要](#--mod---)
- [Lua のテーブル](#lua-----)
- [Module System](#module-system)
  - [Rectangle](#rectangle)
  - [Vector](#vector)
  - [Quaternion](#quaternion)
  - [Key Emulator](#key-emulator)
  - [Refs Controller](#refs-controller)
  - [Block Info](#block-info)
  - [Machine Info](#machine-info)
  - [Raycast Hit](#raycast-hit)
  - [Collider](#collider)
  - [Line Renderer (WIP)](#line-renderer--wip-)
  - [Shape](#shape)
  - [Player Info](#player-info)
  - [Level Entity](#level-entity)
- [Mod libraries](#mod-libraries)
  - [Math](#math)
  - [Rectangle](#rectangle-1)
  - [Texture](#texture)
  - [Graphical user interface](#graphical-user-interface)
  - [Vector](#vector-1)
  - [Quaternion](#quaternion-1)
  - [Machine](#machine)
  - [Input](#input)
  - [Cursor](#cursor)
  - [Physics](#physics)
  - [Players](#players)
  - [Lines](#lines)
  - [Shapes](#shapes)
  - [Screen](#screen)
  - [Chat](#chat)
  - [Level Entitites](#level-entities)
  - [Time](#time)

## 導入

この mod は、コンパイルの手順を踏まずにゲーム内で Lua スクリプトを作成して実行する機能を提供し、マルチプレイにも対応することで、より複雑なマシンを作成することを補助します。スクリプトはローカルプレイヤーのマシンのみ制御でき、レベルオブジェクトやほかのプレイヤーのマシンには一切影響を与えません。

[UniLua](https://github.com/xebecnan/UniLua)の著者さんありがとう！

## 便利なリンク

- [Lua 5.2 Reference Manual.](https://www.lua.org/manual/5.2/)
- [Unity – Manual: Order of execution for event functions.](https://docs.unity3d.com/Manual/ExecutionOrder.html)
- [UnityEngine.GUI.](https://docs.unity3d.com/ru/current/ScriptReference/GUI.html)
- [Unity – Scripting API: Vector4.](https://docs.unity3d.com/ScriptReference/Vector4.html)
- [Unity – Scripting API: Quaternion.](https://docs.unity3d.com/ScriptReference/Quaternion.html)
- [Unity – Scripting API: Rect.](https://docs.unity3d.com/ScriptReference/Rect.html)
- [Unity – Scripting API: Input.](https://docs.unity3d.com/ScriptReference/Input.html)
- [Unity – Scripting API: Physics.](https://docs.unity3d.com/ScriptReference/Physics.html)

## この Mod でできること

- マシンをロードしたり、新規作成したりすると、MOD はそのマシンの LuaRoot ファイルを探し、あれば自動的にロードします。無い場合は、現在のマシンに新しい LuaRoot を作成します。
- LuaRoot は全ての Lua ファイルやフォルダが格納されているディレクトリです。Ctrl+L を押すと表示される Mod メニューの`Open LuaRoot`ボタンでこのフォルダを開けます。
- マシンを再生すると、Mod は`main.lua`というスクリプトを実行し、致命的なエラーが無ければ、Mod は LuaRoot をマシンに保存します。
- マシンを保存すると、Lua のセーブも行われます。`Save LuaRoot manualy`ボタンでも保存されます。
- Machine のスクリプトには全ての unity のコールバックが含まれます。デフォルトの Lua スクリプトファイルには全てのコールバックについて簡単な説明書きが書いてあります。

## この Mod の概要

- 主な機能として、play、update、late_update、fixed_update、on_gui があります。これらに関しては[Unity Scripting API](https://docs.unity3d.com/Manual/ExecutionOrder.html) を参照してください。
  - `play` はシミュレーション開始時に読み込まれます。ほとんど役に立ちません。
  - `update` はフレーム更新のたびに読み込まれます。 [プレイヤーの入力の検出](#Input)に用います。
  - `late_update` はフレーム更新後に呼び出されます。
  - `fixed_update` は 1 秒ごとに一定回数（100Hz）呼び出されます。物理演算などに用います。
  - `on_gui` は、画面上に GUI を描画するためだけに呼び出されます。
- キーのエミュレートは [key emulator](#key-emulator)によって行います。起動、停止、クリックを行うことができます。

```lua
local some_key_emulator = machine.new_key_emulator('c')
some_key_emulator.start()
some_key_emulator.stop()
some_key_emulator.click()
```

- パーツ設定のそれぞれのスライダーの値は、新しい [`reference controller`](#refs-controller)を作成することで変更できます。reference controller は、同じ`reference key`が与えられたパーツには同じ制御を行います。

1. ブロックに`reference key`を割り当てます。ここでは車輪を用います。車輪を強制的に回転させるのではなく、速度を変えているので、自動をオンにするのを忘れないようにしましょう。この画像の場合、`reference key`は `rotor`と名付けました。

![Assign reference key to the block.](https://i.imgur.com/woPp6Tk.png)

2. 変更したいスライダーの mapper type を調べます。`ctrl+L`を押した状態でパーツ設定を開くと確認できます。 ここでは `speed`のスライダーの値を変更することにします。

![Find out mapper type key name of the slider you are changing.](https://i.imgur.com/8dZKDDo.png)

3. 新しい [`reference controller`](#refs-controller) を作り、速度を設定します。

```lua
local rotor = machine.get_refs_control('rotor')
rotor.set_slider('speed', 0.5)
```

- ステアリングヒンジ等の操舵角の調整は、[`reference controller`](#refs-controller)を作成し、`set_steering`を用い、以下のように行えます。

```lua
local hinge = machine.get_refs_control('hinge')
hinge.set_steering(45)
```

- ブロックの位置や回転、速度などの情報は、新たに[`block info`](#block-info)を作成することで取得できます。

```lua
local machine_info = machine.get_machine_info()
local starting_block = machine_info.get_block_info(0)
local position = starting_block.position()
```

- また、他のプレイヤーのブロックやマシンの情報を得ることも可能です。

```lua
for i = 0, players.count() - 1 do
	local player = players.get(i)
	if not player.is_local_player() and player.is_simulating() then
		local enemy_position = players.get(i).get_machine_info().get_block_info(0).position()
		print('enemy at height ' .. enemy_position.y)
	end
end
```

- レイキャスト（センサーみたいなこと）は[`physics`](#physics)を用いて行えます。

```lua
local raycast_start = vector.add(starting_block.position(), vector.multiply(starting_block.up(), -0.5))
local raycast_direction = vector.multiply(starting_block.up(), -1)
local raycast_hit = physics.raycast(raycast_start, raycast_direction)
```

- 指定された半径内のコライダー情報の取得なんかも[`physics`](#physics)でできます。

```lua
local colliders = physics.overlap_sphere(starting_block.position(), 5)
for i in pairs(colliders) do
	print(colliders[i].is_block)
end
```

- 線の描画は[`lines`](#lines)を使って行います。

```lua
local line = lines.new_line_renderer()
line.set_points(vector.new(0, 0, 0), vector.new(10, 10, 10))
```

- チャットメッセージは、新しい[`chat listener`](#chat)を作成することで処理できます。 コールバック関数を宣言した後にリスナーを追加しなければならないことを忘れずに。

```lua
local function on_chat(sender, text)
	print(sender .. ' just said ' .. text)
end

chat.add_listener(on_chat)
```

頭にニックネームをつけずにリッチテキストでチャットメッセージを書く事ができます。

```lua
chat.set_visible(true)

chat.write_local('<color=\"red\">Only you can see this!</color>')
chat.write_team('<color=\"red\">Only your team can see this!</color>')
chat.write_global('<color=\"green\">Hello, everyone!</color>')
```

- 新しい機能もドシドシ募集中！

## Module System

In general module system allows you to use same script to control different parts of the machine separately.
### Example
You can build one rocket and write one script, copy it many times and create new module with `rocket.lua` script attached for each rocket.
Also you can find example machine at the workshop page of the mod.

### Usage
1. Enable advanced building mode in setting tab at top right corner while in building mode.
2. Open Lua Scripting window by pressing `Ctrl`+`L`
3. Open LuaRoot folder by pressing `Open LuaRoot folder`
4. Make a copy of your `main.lua` script and rename it if you want to.
5. Press `Modules` button to open Modules window.
6. Press `New` to create a new module.
7. Set name you want and enter script file name of script that that you created earlier.
8. Select translate blocks tool.
9. Press `Set blocks` near your module.
10. Now using selection (press left mouse button and drag) select all blocks that only be accessible in your module's script. 
_Other scripts cant reach these blocks even if they have same reference keys. You can check what blocks are under control of the module by pressing `Select` with translate blocks tool. Notice: starting block can be reached only by build index. So it cannot be selected._

## Lua のテーブル

この Mod で使われている Lua インタプリンタにはオブジェクト指向プログラミングのようなものはありませんが、テーブル型はあります！テーブル型は値を格納したり、関数を格納したりできます。但し参照は無く、毎回新しいテーブルが生成されるだけなので注意してください（参照はいずれ導入するかも）。

### Rectangle

矩形

Created by [rectangle library](#rectangle-1) using `rect.new(...)`

| **field**  | **type** |
| ---------- | -------- |
| **x**      | `int`    |
| **y**      | `int`    |
| **width**  | `int`    |
| **height** | `int`    |

### Vector

ベクトル

Created by [vector library](#vector-1) using `vector.new(...)`

| **field** | **type** |
| --------- | -------- |
| **x**     | `number` |
| **y**     | `number` |
| **z**     | `number` |
| **w**     | `number` |

### Quaternion

Created by [quaternion library](#quaternion-1) using `quaternion.euler(...)`

| **field** | **type** |
| --------- | -------- |
| **x**     | `number` |
| **y**     | `number` |
| **z**     | `number` |
| **w**     | `number` |

### Key Emulator

キーのエミュレーター

Created by [machine](#machine) library using `machine.new_key_emulator(...)`.

| **field**  | **type**                                |
| ---------- | --------------------------------------- |
| **start**  | _function_ (no args; `void`)            |
| **stop**   | _function_ (no args; `void`)            |
| **click**  | _function_ (no args; `void`)            |
| **active** | _function_ (no args; returns `boolean`) |

### Refs Controller

リファレンスコントローラー

Created by [machine](#machine) library using `machine.get_refs_control(...)`.

| **field**        | **type**                                                       |
| ---------------- | -------------------------------------------------------------- |
| **set_slider**   | _function_ (args: `string` mapper_key, `number` value; `void`) |
| **set_steering** | _function_ (args: `number` angle; `void`)                      |

### Block Info

ブロックの情報

Created by [machine info](#machine-info) using `machine_info.get_block_info(...)`.

| **field**            | **type**                                          |
| -------------------- | ------------------------------------------------- |
| **position**         | _function_ (no args; returns [`vector`](#vector)) |
| **forward**          | _function_ (no args; returns [`vector`](#vector)) |
| **right**            | _function_ (no args; returns [`vector`](#vector)) |
| **up**               | _function_ (no args; returns [`vector`](#vector)) |
| **rotation**         | _function_ (no args; returns [`vector`](#vector)) |
| **being_vacuumed**   | _function_ (no args; returns `boolean`)           |
| **id**               | _function_ (no args; returns `int`)               |
| **build_index**      | _function_ (no args; returns `int`)               |
| **health**           | _function_ (no args; returns `number`)            |
| **burning**          | _function_ (no args; returns `boolean`)           |
| **flipped**          | _function_ (no args; returns `boolean`)           |
| **frozen**           | _function_ (no args; returns `boolean`)           |
| **in_wind**          | _function_ (no args; returns `boolean`)           |
| **destroyed**        | _function_ (no args; returns `boolean`)           |
| **zero_g**           | _function_ (no args; returns `boolean`)           |
| **original_mass**    | _function_ (no args; returns `number`)            |
| **scale**            | _function_ (no args; returns [`vector`](#vector)) |
| **velocity**         | _function_ (no args; returns [`vector`](#vector)) |
| **angular_velocity** | _function_ (no args; returns [`vector`](#vector)) |

### Machine Info

マシンの情報

Created by [machine](#machine) using `machine.get_machine_info(...)`.

| **field**                                                       | **type**                                                                                                   |
| --------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| **get_block_info** _(local machine only)_                       | _function_ (args: `string` ref_key, `int` index_of_all _(optional)_; returns [`block info`](#block-info)) |
| **get_block_info** _(both local and another player\`s machine)_ | _function_ (args: `int` build_index; returns [`block info`](#block-info))                                  |
| **block_count**                                                 | _function_ (no args; returns `int`)                                                                        |
| **cluster_count**                                               | _function_ (no args; returns `int`)                                                                        |
| **center**                                                      | _function_ (no args; returns [`vector`](#vector))                                                          |
| **mass**                                                        | _function_ (no args; returns `number`)                                                                     |
| **middle**                                                      | _function_ (no args; returns [`vector`](#vector))                                                          |
| **name**                                                        | _function_ (no args; returns `string`)                                                                     |
| **player_id**                                                   | _function_ (no args; returns `int`)                                                                        |
| **player**                                                      | _function_ (no args; returns [`player info`](#player-info))                                                |
| **position**                                                    | _function_ (no args; returns [`vector`](#vector))                                                          |
| **rotation**                                                    | _function_ (no args; returns [`vector`](#vector))                                                          |
| **velocity**                                                    | _function_ (no args; returns [`vector`](#vector))                                                          |
| **angular_velocity**                                            | _function_ (no args; returns [`vector`](#vector))                                                          |
| **size**                                                        | _function_ (no args; returns [`vector`](#vector))                                                          |
| **unbreakable**                                                 | _function_ (no args; returns `boolean`)                                                                    |
| **infinite_ammo**                                               | _function_ (no args; returns `boolean`)                                                                    |
| **is_dragging_blocks**                                          | _function_ (no args; returns `boolean`)                                                                    |
| **team**                                                        | _function_ (no args; returns `int`)                                                                        |
| **is_simulating**                                               | _function_ (no args; returns `boolean`)                                                                    |

### Raycast Hit

レイキャストのヒット判定

Created by [physics](#physics) using `physics.raycast(...)`.

| **field**          | **type**                                                  |
| ------------------ | --------------------------------------------------------- |
| **distance**       | `number`                                                  |
| **point**          | [`vector`](#vector)                                       |
| **normal**         | [`vector`](#vector)                                       |
| **is_block**       | `boolean`                                                 |
| **get_block_info** | _function_ (no args; returns [`block info`](#block-info)) |

### Collider

コライダー

Created by [physics](#physics) using `physics.overlap_sphere(...)`.

| **field**          | **type**                                                  |
| ------------------ | --------------------------------------------------------- |
| **is_block**       | `boolean`                                                 |
| **get_block_info** | _function_ (no args; returns [`block info`](#block-info)) |

### Line Renderer (WIP)

線の描画

Created by [lines](#lines) library using `lines.new_line_renderer()`.

| **field**      | **type**                                                                |
| -------------- | ----------------------------------------------------------------------- |
| **set_points** | _function_ ([`vector`](#vector) start, [`vector`](#vector) end; `void`) |
| **set_width**  | _function_ (`number` start_size, `number` end_size; `void`)             |
| **set_color**  | _function_ ([`vector`](#vector) color; `void`)                          |

### Shape

Created by [shapes](#shapes) library using `shapes.new_...()`.

| **field**      | **type**                                                                |
| -------------- | ----------------------------------------------------------------------- |
| **set_position** | _function_ ([`vector`](#vector) position; `void`) |
| **set_rotation** | _function_ ([`quaternion`](#quaternion) rotation; `void`) |
| **set_scale** | _function_ ([`vector`](#vector) scale; `void`) |
| **set_color** | _function_ ([`vector`](#vector) color; `void`) |

### Player Info

Created by [players](#players) library using `players.get(...)` and other.

| **field**            | **type**                                                      |
| -------------------- | ------------------------------------------------------------- |
| **in_local_sim**     | _function_ (no args; returns `boolean`)                       |
| **is_host**          | _function_ (no args; `boolean`)                               |
| **is_local_player**  | _function_ (no args; returns `boolean`)                       |
| **is_spectator**     | _function_ (no args; returns `boolean`)                       |
| **is_simulating**    | _function_ (no args; returns `boolean`)                       |
| **name**             | _function_ (no args; returns `string`)                        |
| **id**               | _function_ (no args; returns `int`)                           |
| **team**             | _function_ (no args; returns `id`)                            |
| **get_machine_info** | _function_ (no args; returns [`machine info`](#machine-info)) |

### Level Entity

Created by [entities](#level-entities) library using `entities.get(...)` and other.

| **field**        | **type**                                          |
| ---------------- | ------------------------------------------------- |
| **position**     | _function_ (no args; returns [`vector`](#vector)) |
| **rotation**     | _function_ (no args; returns [`vector`](#vector)) |
| **scale**        | _function_ (no args; returns [`vector`](#vector)) |
| **velocity**     | _function_ (no args; returns [`vector`](#vector)) |
| **is_destroyed** | _function_ (no args; returns `bool`)              |
| **id**           | _function_ (no args; returns `int`)               |
| **name**         | _function_ (no args; returns `string`)            |
| **category**     | _function_ (no args; returns `string`)            |
| **team**         | _function_ (no args; returns `int`)               |
| **max_health**   | _function_ (no args; returns `number`)            |
| **health**       | _function_ (no args; returns `number`)            |

## Mod libraries

注意！関数がテーブルを返すたびに、そのテーブルに参照を返すのではなく、**新しい**テーブルを作成します。つまり、`fixed_update`ループの中では、[`block_info`](#block-info)のような大きなテーブルは作ってはいけません。代わりに、スクリプトの先頭や`play`コールバックで[`block info`](#block-info) を作成するようにしてください。
### Math

`math`

Math library.

| **function** | **arguments**                                                                                   | **return values**         |
| ------------ | ----------------------------------------------------------------------------------------------- | ------------------------- |
| **abs**      | `number`  x | `number` |
| **acos**      | `number`  x | `number` |
| **asin**      | `number`  x | `number` |
| **atan2**      | `number`  y, `number`  x | `number` |
| **atan**      | `number`  x | `number` |
| **ceil**      | `number`  x | `number` |
| **cosh**      | `number`  x | `number` |
| **cos**      | `number`  x | `number` |
| **deg**      | `number`  x | `number` |
| **exp**      | `number`  x | `number` |
| **floor**      | `number`  x | `number` |
| **fmod**      | `number`  x, `number`  y | `number`,  |
| **frexp**      | `number`  x | `number`, `number` |
| **ldexp**      | `number`  x, `number`  y | `number` |
| **log10**      | `number`  x | `number` |
| **log**      | `number`  x, `number` base _(optional)_ | `number` |
| **max**      | _multiple `number` arguments_ | `number` |
| **min**      | _multiple `number` arguments_ | `number` |
| **modf**      | `number`  x | `number`, `number` |
| **pow**      | `number`  x, `number`  y | `number` |
| **rad**      | `number`  x | `number` |
| **random**      | | `number` |
| **random**      | `number`  upper | `number`|
| **random**      | `number`  lower, `number`  upper | `number`|
| **randomseed**      | `number`  seed | `void` |
| **sinh**      | `number`  x | `void` |
| **sin**      | `number`  x | `number` |
| **sqrt**      | `number`  x | `number` |
| **tanh**      | `number`  x | `number` |
| **tan**      | `number`  x | `number` |
| **lerp**      | `number`  a, `number`  b, `number`  t | `number` |
| **inverse_lerp**      | `number`  a, `number`  b, `number`  t | `number` |
| **lerp_unclamped**      | `number`  a, `number`  b, `number`  t | `number` |
| **lerp_angle**      | `number`  a, `number`  b, `number`  t | `number` |
| **clamp**      | `number`  a, `number`  min, `number` max | `number` |
| **clamp01**      | `number`  a | `number` |
| **approximately**      | `number`  a, `number`  b | `bool` |
| **round**      | `number`  x | `number` |
| **closest_power_of_two**      | `number`  x | `number` |
| **delta_angle**      | `number`  a, `number`  b | `number` |
| **gamma**      | `number`  value, `number`  absmax, `number` gamma | `number` |
| **gamma_to_linear_space** | `number`  x | `number` |
| **linear_to_gamma_space** | `number`  x | `number` |
| **move_towards**      | `number` current, `number`  target, `number`  max_delta | `number` |
| **is_power_of_two**      | `number`  x | `bool` |
| **perlin_noise** | `number`  x, `number`  y | `number` |
| **ping_pong** | `number`  t, `number`  length | `number` |
| **repeat** | `number`  t, `number`  length | `number` |
| **sign**      | `number`  x | `number` |
| **smoothstep**      | `number`  from, `number`  to, `number`  t | `number` |

### Rectangle

矩形

`rect`

GUI で使います。

| **function** | **arguments**                                                                                   | **return values**         |
| ------------ | ----------------------------------------------------------------------------------------------- | ------------------------- |
| **new**      | `int` x _(optional)_, `int` y _(optional)_, `int` width _(optional)_, `int` height _(optional)_ | [`rectangle`](#rectangle) |

### Texture

`texture`

Used by GUI library.

| **function**    | **arguments**         | **return values**    |
| --------------- | --------------------- | -------------------- |
| **from_base64** | `string` base64_image | `number` texture_ref |

### Graphical user interface

`gui`

GUI ライブラリは `UnityEngine.GUI` クラスをベースにしていますが、引数が変更されたクラスもあります。詳しくは[Useful Links](#useful-links)の Unity Scripting API を参照してください。

| **function**                                | **arguments**                                                                                                       | **return values**         |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------- |
| **world_to_screen_point**                   | [`vector`](#vector) world_position                                                                                  | [`vector`](#vector)       |
| **draw_texture**                            | [`rectangle`](#rectangle) position, `number` texture_ref                                                            |                           |
| **rotate_around_point**                            | `number` angle, [`vector`](#vector) point                                                            |                           |
| **scale_around_point**                            | [`vector`](#vector) scale, [`vector`](#vector) point                                                            |                           |
| **label**                                   | [`rectangle`](#rectangle) position, `string` text                                                                   |                           |
| **button**                                  | [`rectangle`](#rectangle) position, `string` text                                                                   | `boolean`                 |
| **toggle**                                  | [`rectangle`](#rectangle) position, `boolean` value, `string` text                                                  | `boolean`                 |
| **begin_group**                             | [`rectangle`](#rectangle) position                                                                                  |                           |
| **begin_scroll_view**                       | [`rectangle`](#rectangle) position, [`vector`](#vector) scroll_position, [`rectangle`](#rectangle) view_rect        |                           |
| **box**                                     | [`rectangle`](#rectangle) position, `string` text                                                                   |                           |
| **bring_window_to_front**                   | `int` window_id                                                                                                     |                           |
| **bring_window_to_back**                    | `int` window_id                                                                                                     |                           |
| **drag_window**                             |                                                                                                                     |                           |
| **end_group**                               |                                                                                                                     |                           |
| **end_scroll_view**                         |                                                                                                                     |                           |
| **focus_control**                           | `string` name                                                                                                       |                           |
| **focus_window**                            | `string` name                                                                                                       |                           |
| **get_name_of_focused_control**             |                                                                                                                     | `string`                  |
| **horizontal_scrollbar**                    | [`rectangle`](#rectangle) position, `number` value, `number` size, `number` left_value, `number` right_value        | `number`                  |
| **horizontal_slider**                       | [`rectangle`](#rectangle) position, `number` value, `number` left_value, `number` right_value                       | `number`                  |
| **modal_window** _(arguments were changed)_ | `int` id, [`rectangle`](#rectangle) client*rect, `string` text, \_function* (args: `int` window_id; `void`)         | [`rectangle`](#rectangle) |
| **password_field**                          | [`rectangle`](#rectangle) position, `string` password, `char` mask                                                  | `string`                  |
| **repeat_button**                           | [`rectangle`](#rectangle) position, `string` text                                                                   | `boolean`                 |
| **scroll_to**                               | [`rectangle`](#rectangle) position                                                                                  |                           |
| **selection_grid**                          | [`rectangle`](#rectangle) position, `int` selected, `string` array texts, `int` x_count                             | `int`                     |
| **set_next_control_name**                   | `string` name                                                                                                       |                           |
| **text_area**                               | [`rectangle`](#rectangle) position, `string` text                                                                   | `string`                  |
| **text_field**                              | [`rectangle`](#rectangle) position, `string` text                                                                   | `string`                  |
| **unfocus_window**                          |                                                                                                                     |                           |
| **vertical_scrollbar**                      | [`rectangle`](#rectangle) position, `number` value, `number` size, `number` top_value, `number` buttom_value        | `number`                  |
| **vertical_slider**                         | [`rectangle`](#rectangle) position, `number` value, `number` top_value, `number` buttom_value                       | `number`                  |
| **window** _(arguments are changed)_        | `int` window*id, [`rectangle`](#rectangle) client_rect, `string` title, \_function* (args: `int` window_id; `void`) | [`rectangle`](#rectangle) |

### Vector

`vector`

Basic Vector4 library based on `UnityEngine.Vector4`. See Unity Scripting API about Vector4 in [Useful Links](#useful-links).

| **function**         | **arguments**                                                                                      | **return values**   |
| -------------------- | -------------------------------------------------------------------------------------------------- | ------------------- |
| **new**              | `number` w _(optional)_, `number` y _(optional)_, `number` z _(optional)_, `number` w _(optional)_ | [`vector`](#vector) |
| **distance**         | [`vector`](#vector) a, [`vector`](#vector) b                                                       | `number`            |
| **dot**              | [`vector`](#vector) a, [`vector`](#vector) b                                                       | `number`            |
| **lerp**             | [`vector`](#vector) a, [`vector`](#vector) b, `number` t                                           | [`vector`](#vector) |
| **lerp_unclamped**   | [`vector`](#vector) a, [`vector`](#vector) b, `number` t                                           | [`vector`](#vector) |
| **magnitude**        | [`vector`](#vector) a                                                                              | `number`            |
| **max**              | [`vector`](#vector) lhs, [`vector`](#vector) rhs                                                   | [`vector`](#vector) |
| **min**              | [`vector`](#vector) lhs, [`vector`](#vector) rhs                                                   | [`vector`](#vector) |
| **move_towards**     | [`vector`](#vector) current, [`vector`](#vector) target, `number` max_distance_delta               | [`vector`](#vector) |
| **normalize**        | [`vector`](#vector) a                                                                              | [`vector`](#vector) |
| **project**          | [`vector`](#vector) a, [`vector`](#vector) b                                                       | [`vector`](#vector) |
| **scale**            | [`vector`](#vector) a, [`vector`](#vector) b                                                       | [`vector`](#vector) |
| **add**              | [`vector`](#vector) a, [`vector`](#vector) b                                                       | [`vector`](#vector) |
| **subtract**         | [`vector`](#vector) a, [`vector`](#vector) b                                                       | [`vector`](#vector) |
| **negative**         | [`vector`](#vector) a                                                                              | [`vector`](#vector) |
| **multiply**         | [`vector`](#vector) a, `number` b                                                                  | [`vector`](#vector) |
| **equals**           | [`vector`](#vector) a, [`vector`](#vector) b                                                       | `boolean`           |
| **angle**            | [`vector`](#vector) from, [`vector`](#vector) to                                                   | `number`            |
| **clamp_magnitude**  | [`vector`](#vector) a, `number` max_length                                                         | [`vector`](#vector) |
| **cross**            | [`vector`](#vector) a, [`vector`](#vector) b                                                       | [`vector`](#vector) |
| **project_on_plane** | [`vector`](#vector) point, [`vector`](#vector) normal                                              | [`vector`](#vector) |
| **reflect**          | [`vector`](#vector) in_direction, [`vector`](#vector) in_normal                                    | [`vector`](#vector) |

### Quaternion

`quaternion`

Basic Quaternion library based on `UnityEngine.Quaternion`. See Unity Scripting API about Quaternion in [Useful Links](#useful-links).

| **function**           | **arguments**                                                                                | **return values**           |
| ---------------------- | -------------------------------------------------------------------------------------------- | --------------------------- |
| **new** | `number` w _(optional)_, `number` y _(optional)_, `number` z _(optional)_| [`quaternion`](#quaternion) |
| **new** | [`vector`](#vector) vector | [`quaternion`](#quaternion) |
| **euler**              | `number` w _(optional)_, `number` y _(optional)_, `number` z _(optional)_                    | [`quaternion`](#quaternion) |
| **euler**              | [`vector`](#vector) vector                                                                   | [`quaternion`](#quaternion) |
| **angle**              | [`quaternion`](#quaternion) a, [`quaternion`](#quaternion) b                                 | `number`                    |
| **angle_axis**         | `number` angle, [`vector`](#vector) axis                                                     | [`quaternion`](#quaternion) |
| **dot**                | [`quaternion`](#quaternion) a, [`quaternion`](#quaternion) b                                 | `number`                    |
| **from_to_rotation**   | [`vector`](#vector) from_rotation, [`vector`](#vector) to_direction                          | [`quaternion`](#quaternion) |
| **inverse**            | [`quaternion`](#quaternion) a                                                                | [`quaternion`](#quaternion) |
| **lerp**               | [`quaternion`](#quaternion) a, [`quaternion`](#quaternion) b, `number` t                     | [`quaternion`](#quaternion) |
| **lerp_unclamped**     | [`quaternion`](#quaternion) a, [`quaternion`](#quaternion) b, `number` t                     | [`quaternion`](#quaternion) |
| **slerp**              | [`quaternion`](#quaternion) a, [`quaternion`](#quaternion) b, `number` t                     | [`quaternion`](#quaternion) |
| **slerp_unclamped**    | [`quaternion`](#quaternion) a, [`quaternion`](#quaternion) b, `number` t                     | [`quaternion`](#quaternion) |
| **look_rotation**      | [`vector`](#vector) forward, [`vector`](#vector) upwards                                     | [`quaternion`](#quaternion) |
| **rotate_towards**     | [`quaternion`](#quaternion) from, [`quaternion`](#quaternion) to, `number` max_degrees_delta | [`quaternion`](#quaternion) |
| **multiply**           | [`quaternion`](#quaternion) a, [`quaternion`](#quaternion) b                                 | [`quaternion`](#quaternion) |
| **multiply_on_vector** | [`quaternion`](#quaternion) a, [`vector`](#vector) b                                         | [`vector`](#vector)         |
| **equals**             | [`quaternion`](#quaternion) a, [`quaternion`](#quaternion) b                                 | `boolean`                   |

### Machine

マシン

`machine`

キーのエミュレート、スライダとステアリングの制御、マシン情報のためのライブラリ。

| **function**         | **arguments**     | **return values**                      |
| -------------------- | ----------------- | -------------------------------------- |
| **new_key_emulator** | `string` key_code | [`key emulator`]())                    |
| **get_refs_control** | `string` ref_key  | [`refs controller`](#refs-controller)) |
| **get_machine_info** |                   | [`machine info`](#machine-info))       |

### Input

入力

`input`

キーボード、マウス、ジョイスティックなどから直接入力を行うためのライブラリ。詳しくは[Useful Links](#useful-links)の Unity Scripting API を参照してください。

| **function**                | **arguments**      | **return values**   |
| --------------------------- | ------------------ | ------------------- |
| **mouse_screen_position**   |                    | [`vector`](#vector) |
| **mouse_raycast_hit_point** |                    | [`vector`](#vector) |
| **mouse_raycast_hit**        || [`raycast hit`](#raycast-hit) |
| **get_axis**                | `string` axis      | `number`            |
| **get_axis_raw**            | `string` axis      | `number`            |
| **get_key**                 | `string` key_code  | `boolean`           |
| **get_key_down**            | `string` key_code  | `boolean`           |
| **get_mouse_button**        | `int` mouse_button | `boolean`           |
| **get_mouse_button_down**   | `int` mouse_button | `boolean`           |
| **get_mouse_button_up**     | `int` mouse_button | `boolean`           |
| **any_key**                 |                    | `boolean`           |
| **any_key_down**            |                    | `boolean`           |
| **mouse_scroll_delta**            |                    | [`vector`](#vector)           |
| **main_camera_position**            |                    | [`vector`](#vector)           |

### Cursor

カーソル

`cursor`

マウスカーソルのライブラリ。

| **function**  | **arguments**   | **return values** |
| ------------- | --------------- | ----------------- |
| **set_state** | `boolean` state |                   |

### Physics

物理

`physics`

物理関係の情報を得るためのライブラリ。詳しくは[Useful Links](#useful-links)の Unity Scripting API を参照してください。

| **function**       | **arguments**                                             | **return values**             |
| ------------------ | --------------------------------------------------------- | ----------------------------- |
| **raycast**        | [`vector`](#vector) origin, [`vector`](#vector) direction | [`raycast hit`](#raycast-hit) |
| **overlap_sphere** | [`vector`](#vector) origin, `number` radius, `int` layer_mask _(optional)_               | [`collider`](#collider) array |
| **overlap_box** | [`vector`](#vector) center, [`vector`](#vector) half_extents, [`quaternion`](#quaternion) rotation _(optional)_, `int` layer_mask _(optional)_              | [`collider`](#collider) array |
| **overlap_capsule** | [`vector`](#vector) point0, [`vector`](#vector) point1, `number` radius, `int` layer_mask _(optional)_               | [`collider`](#collider) array |
| **check_sphere** | [`vector`](#vector) origin, `number` radius, `int` layer_mask _(optional)_               | `bool` |
| **check_box** | [`vector`](#vector) center, [`vector`](#vector) half_extents, [`quaternion`](#quaternion) rotation _(optional)_, `int` layer_mask _(optional)_              | `bool`|
| **check_capsule** | [`vector`](#vector) point0, [`vector`](#vector) point1, `number` radius, `int` layer_mask _(optional)_               | `bool` |
| **sphere_cast** | [`vector`](#vector) origin, [`vector`](#vector) direction, `number` radius, `number` max_distance, `int` layer_mask _(optional)_               | `bool` |
| **box_cast** | [`vector`](#vector) center, [`vector`](#vector) half_extents, [`vector`](#vector) direction, `number` max_distance, [`quaternion`](#quaternion) rotation _(optional)_, `int` layer_mask _(optional)_              | `bool`|
| **capsule_cast** | [`vector`](#vector) point0, [`vector`](#vector) point1, `number` radius, [`vector`](#vector) direction, `number` max_distance, `int` layer_mask _(optional)_               | `bool` |
| **line_cast** | [`vector`](#vector) stard, [`vector`](#vector) end, `int` layer_mask _(optional)_               | `bool` |
| **gravity**        |                                                           | [`vector`](#vector)           |

### Players

プレイヤー

`players`

マルチプレイのセッションの情報を得るためのライブラリ。

| **function** | **arguments**      | **return values**                   |
| ------------ | ------------------ | ----------------------------------- |
| **count**    |                    | `int`                               |
| **get**      | `int` player_index | [`player info`](#player-info)       |
| **by_id**    | `int` network_id   | [`player info`](#player-info)       |
| **get_all**  |                    | [`player info`](#player-info) array |

### Lines

`lines`

線を描画するライブラリ（ローカルのみで動きます）。

| **function**          | **arguments** | **return values**                     |
| --------------------- | ------------- | ------------------------------------- |
| **new_line_renderer** |               | [`line renderer`](#line-renderer-wip) |

### Shapes

`shapes`

Library for drawing 3D debug shapes (only local client).

| **function**          | **arguments** | **return values**                     |
| --------------------- | ------------- | ------------------------------------- |
| **new_sphere** | [`vector`](#vector) position, [`quaternion`](#quaternion) rotation, [`vector`](#vector) scale, [`vector`](#vector) color,  | [`shape`](#shape) |
| **new_capsule** | [`vector`](#vector) position, [`quaternion`](#quaternion) rotation, [`vector`](#vector) scale, [`vector`](#vector) color,  | [`shape`](#shape) |
| **new_cylinder** | [`vector`](#vector) position, [`quaternion`](#quaternion) rotation, [`vector`](#vector) scale, [`vector`](#vector) color,  | [`shape`](#shape) |
| **new_cube** | [`vector`](#vector) position, [`quaternion`](#quaternion) rotation, [`vector`](#vector) scale, [`vector`](#vector) color,  | [`shape`](#shape) |
| **new_plane** | [`vector`](#vector) position, [`quaternion`](#quaternion) rotation, [`vector`](#vector) scale, [`vector`](#vector) color,  | [`shape`](#shape) |
| **new_quad** | [`vector`](#vector) position, [`quaternion`](#quaternion) rotation, [`vector`](#vector) scale, [`vector`](#vector) color,  | [`shape`](#shape) |

### Screen

画面

`screen`

ゲーム画面の大きさなどの情報を得るためのライブラリ。

| **function**   | **arguments** | **return values** |
| -------------- | ------------- | ----------------- |
| **width**      |               | `number`          |
| **height**     |               | `number`          |
| **fullscreen** |               | `boolean`         |
| **dpi**        |               | `number`          |

### Chat

チャット

`chat`

チャットメッセージを操作したり、書いたりするためのライブラリ。

| **function**     | **arguments**                                             | **return values** |
| ---------------- | --------------------------------------------------------- | ----------------- |
| **add_listener** | _function_ (args: `string` sender, `string` text; `void`) |                   |
| **set_visible**  | `boolean` state                                           |                   |
| **write_local**  | `string` text                                             |                   |
| **write_team**   | `string` text                                             |                   |
| **write_global** | `string` text                                             |                   |
| **clear**        |                                                           |                   |

### Level Entities

`entities`

Library for getting information about level entities (works only with level editor and multiplayer).

| **function**            | **arguments**                               | **return values**         |
| ----------------------- | ------------------------------------------- | ------------------------- |
| **count**               |                                             | `int`                     |
| **get_all**             |                                             | [`entity`](#level-entity) array |
| **get_all_by_name**     | `string` name                               | [`entity`](#level-entity) array |
| **get_all_by_id**       | `int` id                                    | [`entity`](#level-entity) array |
| **get_all_by_category** | `string` category                           | [`entity`](#level-entity) array |
| **get_all_in_sphere**   | [`vector`](#vector) origin, `number` radius | [`entity`](#level-entity) array |
| **get_nearest**         | [`vector`](#vector) origin                  | [`entity`](#level-entity)|
| **get_nearest_alive**   | [`vector`](#vector) origin                  | [`entity`](#level-entity)|

### Time

`time`

| **function**         | **arguments** | **return values** |
| -------------------- | ------------- | ----------------- |
| **time**             |               | `number`          |
| **delta_time**       |               | `number`          |
| **fixed_delta_time** |               | `number`          |
| **time_scale**       |               | `number`          |

読んでくれてありがとう！
