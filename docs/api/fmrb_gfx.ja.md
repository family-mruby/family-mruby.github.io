# 描画 (FmrbGfx)

`FmrbGfx` は描画 API を提供するクラスです。`FmrbApp` を継承したアプリでは `@gfx` として参照できます。

!!! warning "`present` を呼ぶまで画面に出ない"
    描画コマンドはすべてバッファに蓄積されます。`@gfx.present` を呼んだタイミングでグラフィックス側に渡り、画面に反映されます。

## 座標系

アプリが描いてよい描画領域の左上が原点 (0, 0)、X が右方向、Y が下方向の座標系です。枠のあるウィンドウでは枠の内側 (タイトルバーの下)、枠なし (`window_frame = "none"`) ではウィンドウの左上、全画面では画面の左上です。どの形でも同じコードで描けます。描画領域の大きさは `@user_area_width` × `@user_area_height` です。マウスのイベント (`ev[:x]`、`ev[:y]`)、スプライト、[UI 部品](ui.md) も同じ原点です。

描画領域の外 (枠の上や自前のタイトル) に描くときは、同じキャンバスに描く 2 つめの `FmrbGfx` である `window_gfx` を使います。こちらはウィンドウの左上が (0, 0) です。`clear` はキャンバス全体を塗るので、描画領域を消すときは `clear_user_area` を使います。

ウィンドウ毎に座標系を持ちます。イメージは以下を参照してください。

![座標系](../images/window_coordinate.png)


## 色

RGB332（8bit、R:3 G:3 B:2）を用います。`0x00`〜`0xFF` の整数で指定

一部の色については、`FmrbGfx::WHITE` などの定数もあります。24bit 値から変換する `FmrbGfx.rgb_to_332(r, g, b)` ヘルパーメソッドもあります。

[こちら](https://roger-random.github.io/RGB332_color_wheel_three.js/) のようなサイトで色を確認することもできます。

所定の１色を透過色として利用する機能もあります。

### 描画レイヤーのイメージ

通常の描画レイヤーのイメージ

![描画レイヤーのイメージ](../images/window.png)

フルスクリーン時の描画レイヤーのイメージ

![フルスクリーン描画レイヤーのイメージ](../images/fullscreen.png)

### カラー定数

| 定数 | 値 |
|---|---|
| `FmrbGfx::BLACK` | `0x00` |
| `FmrbGfx::WHITE` | `0xFF` |
| `FmrbGfx::RED` | `0xE0` |
| `FmrbGfx::GREEN` | `0x1C` |
| `FmrbGfx::BLUE` | `0x03` |
| `FmrbGfx::YELLOW` | `0xFC` |
| `FmrbGfx::CYAN` | `0x1F` |
| `FmrbGfx::MAGENTA` | `0xE3` |
| `FmrbGfx::GRAY` | `0x6D` |

### 色変換

```ruby
FmrbGfx.rgb_to_332(255, 128, 0)  # → 0xF0 など
FmrbGfx.hsv_to_rgb(120, 255, 255) # → [r, g, b] (各 0..255)
```

## 制御メソッド

| メソッド | 用途 |
|---|---|
| `clear(color)` | 画面全体をクリア |
| `present` | バッファに蓄積した描画コマンドを画面に反映 |

## 基本図形

すべて末尾に `color`（RGB332）を取ります。

| メソッド | シグネチャ |
|---|---|
| `set_pixel` | `set_pixel(x, y, color)` |
| `draw_line` | `draw_line(x1, y1, x2, y2, color)` |
| `draw_thick_line` | `draw_thick_line(x0, y0, x1, y1, thickness, color)`。1 画素の線を重ねて描きます (描画側に太線がないため) |
| `draw_rect` | `draw_rect(x, y, w, h, color)`（枠のみ） |
| `fill_rect` | `fill_rect(x, y, w, h, color)`（塗りつぶし） |
| `blend_rect` | `blend_rect(x, y, w, h, color, mode:)`（`mode: 0`=ADD, `1`=XOR） |
| `draw_circle` | `draw_circle(x, y, r, color)` |
| `fill_circle` | `fill_circle(x, y, r, color)` |
| `draw_ellipse` | `draw_ellipse(x, y, rx, ry, color)` |
| `fill_ellipse` | `fill_ellipse(x, y, rx, ry, color)` |
| `draw_round_rect` | `draw_round_rect(x, y, w, h, radius, color)` |
| `fill_round_rect` | `fill_round_rect(x, y, w, h, radius, color)` |
| `draw_triangle` | `draw_triangle(x0, y0, x1, y1, x2, y2, color)` |
| `fill_triangle` | `fill_triangle(x0, y0, x1, y1, x2, y2, color)` |
| `draw_arc` | `draw_arc(x, y, r0, r1, angle0, angle1, color)` |
| `fill_arc` | `fill_arc(x, y, r0, r1, angle0, angle1, color)` |

`draw_arc` / `fill_arc` の角度は整数（度数）。`r0` が内径、`r1` が外径。

## 線をまとめて引く・3D の形

線が多いときは、1 本ずつ `draw_line` を呼ぶより、まとめて渡す方が速くなります **(3.8.0 から)**。

| メソッド | 用途 |
|---|---|
| `draw_lines(coords, colors)` | `[x0, y0, x1, y1, ...]` の線をまとめて引く。`colors` は色 1 つか、線ごとの色の配列 |
| `draw_mesh(mesh, cam, x, y, z, yaw:, pitch:, roll:, scale:, color:)` | 3D の形を置いて、回して、カメラから見た線で描く |
| `draw_lines3d(coords, cam, colors)` | `[x0, y0, z0, x1, y1, z1, ...]` の 3D の線をまとめて引く。地面の格子などに |
| `fill_triangles(coords, colors)` | `[x0, y0, x1, y1, x2, y2, ...]` の三角形をまとめて塗る。`colors` は色 1 つか、三角形ごとの色の配列 **(3.9.0 から)** |
| `fill_mesh(mesh, cam, x, y, z, yaw:, pitch:, roll:, scale:, color:, light:)` | `draw_mesh` と同じ置き方で、面を塗る。`Mesh` に `faces:` が要る。`light:` は光の来る向き **(3.9.0 から)** |

形は `FmrbGfx::Mesh` (点と線の表)、見る位置は `FmrbGfx::Camera3D` で、どちらも 1 回作って使い回します。
角度は 1 周が 1024 です。1 回に引ける本数の上限は `FmrbGfx.draw_lines_max` で、Modern とブラウザ版は 4096、
Retro は 1024 です。

```ruby
class CubeDemo < FmrbApp
  def on_create
    @cube = FmrbGfx::Mesh.new(
      [-40, -40, -40, 40, -40, -40, 40, 40, -40, -40, 40, -40,
       -40, -40, 40, 40, -40, 40, 40, 40, 40, -40, 40, 40],
      [0, 1, 1, 2, 2, 3, 3, 0, 4, 5, 5, 6, 6, 7, 7, 4, 0, 4, 1, 5, 2, 6, 3, 7],
      FmrbGfx::CYAN)
    @cam = FmrbGfx::Camera3D.new(
      focal: 220, cx: @user_area_width / 2, cy: @user_area_height / 2)
    @turn = 0
  end

  def on_update
    @turn += 8
    clear_user_area(FmrbGfx::BLACK)
    @gfx.draw_mesh(@cube, @cam, 0, 0, 300, yaw: @turn, pitch: @turn / 2)
    @gfx.present
    33
  end
end
```

- `Mesh` に `faces:` を渡すと、裏を向いた面だけの線を描きません。
- `fill_mesh` は 1 つの形の中で面の前後を並べます。重なる形がいくつもあるときは、`fill_meshes` が全部の面を
  まとめて並べます **(3.9.0 から)**。
- `Camera3D` の `fog_near:`・`fog_far:`・`fog_color:` で、奥の線ほど背景の色に近づきます。
- `cam.project(x, y, z)` は、その点の画面の位置を返します。当たり判定や文字の位置に使えます。

引数のすべては[クラスリファレンス](reference/index.md)にあります。

## テキスト描画

```ruby
@gfx.set_text_size(2)             # 1〜4
@gfx.draw_text(10, 20, "Hello",
               FmrbGfx::BLACK)    # bg なし→透過
@gfx.draw_text(10, 40, "Hi",
               FmrbGfx::WHITE,
               FmrbGfx::BLUE)     # bg あり→不透明
```

| メソッド | 用途 |
|---|---|
| `set_text_size(size)` | テキストサイズ。`1`〜`4` |
| `draw_text(x, y, text, color [, bg_color], mixed: false)` | テキスト描画。`mixed: true` で ASCII/日本語ハイブリッド |
| `set_font(family, size = nil)` | フォント切替（後述） |
| `current_font` / `current_text_size` | 現在のフォント / サイズ（読み取り専用） |

### 幅に収める

今のフォントでピクセル単位に測ります。ASCII と日本語の両方に使えます。状態は持ちません。

| メソッド | 用途 |
|---|---|
| `fit_text(str, width [, mark, mark_width, font])` | 収まる文字列はそのまま返ります。収まらなければ `width` で切り、`mark` (`"…"`、`".."`) を渡していれば末尾に付けます |
| `wrap_text(str, width)` | 1 行か 2 行の配列を返します。残りが 1 行に収まれば最後の空白で、そうでなければ幅で折り、2 行目がまだ長ければ `…` で詰めます |
| `draw_text_lines(x, y, str, width, color, line_h)` | `wrap_text` の行を `line_h` 間隔で描き、最後の行の下の y を返します |
| `draw_button(x, y, w, h, label, fill, fg [, radius])` | 角の丸いボタンの絵。`fill` で塗り、`label` を `fg` で中央に描きます。クリックの判定は含まないので、[`FmrbUI::HitAreas`](ui.md#画面をまるごと描くときのクリック範囲-fmrbuihitareas) と組み合わせます |

```ruby
@gfx.draw_text(x, y, @gfx.fit_text(title, 100, "…"), theme_fg)
@gfx.draw_button(x, y, 60, 16, "OK", theme_accent, theme_fg_light)
```

## 日本語テキスト・フォント切替

`set_font(family, size)` で日本語フォントに切り替えると、UTF-8 文字列を描画できます。

```ruby
# 既定の ASCII フォント（Font0、6x8）
@gfx.set_font(:default)
@gfx.draw_text(10, 20, "Hello", FmrbGfx::BLACK)

# 日本語 8px（misaki_8、システム UI と揃う小さめ）
@gfx.set_font(:ja, 8)
@gfx.draw_text(10, 40, "こんにちは", FmrbGfx::BLACK)

# 日本語 12px（efontJA_12、読みやすい大きめ）
@gfx.set_font(:ja, 12)
@gfx.draw_text(10, 60, "ファミリーmruby", FmrbGfx::BLACK)
```

### 対応フォント

| `family` | `size` | 内容 |
|---|---|---|
| `:default` | （指定不可） | Font0 6x8 ASCII。起動時の既定 |
| `:ja` | `8` | misaki_8 8x8、システム UI と同サイズ |
| `:ja` | `12` | efontJA_12 12x12、読みやすい |
| `:ja` | `16` | efontJA_16 16x16、見出しや資料向け |
| `:ja_bold` | `12` | efontJA_12 の太字 |

### `set_font` は選んだものを返します

入っているフォントは機種によって違います。`set_font` は、入っているものの中から近いものを
選び (無い大きさは 12 に、無い太字は通常の字になります)、実際に選んだ組を
`[family, size]` (または `[:default]`) で返します。

```ruby
got = @gfx.set_font(:ja_bold, 12)
bold_by_hand = (got[0] != :ja_bold)   # 必要なら 1 画素ずらして 2 回描く
```

`text_width` と `font_height` も、実際に選ばれたフォントで測ります。この値で配置を計算すると、
フォントの少ない機種でも崩れません。

### ハイブリッド描画 (`mixed: true`)

ASCII と日本語が混ざった文字列を 1 回の `draw_text` で描けます。ASCII 部分は Font0 (6x8)、UTF-8 マルチバイト部分は misaki_8 (8x8) でレンダリングされます。

```ruby
@gfx.draw_text(10, 20, "puts 'こんにちは'",
               FmrbGfx::BLACK, mixed: true)
```

コード例や英日混在の UI 文字列に便利です。

`draw_text_mixed(x, y, str, color, bg_color = nil)` は同じものの位置引数版です。
キーワード引数は呼ぶたびに Hash を作ります。メモリの確保を避けたい再描画の処理では、
こちらを使ってください。

!!! tip "ウィンドウ枠の描画はフォントを保存・復元"
    基底クラスの枠の描画 (`clear_user_area`、`draw_window_frame`) はタイトルバーを必ず既定の 6x8 で描いてから 呼び出し前のフォント設定を復元 します。アプリ側で毎フレーム `set_font` を再指定する必要はありません。

!!! note "JA フォントの読み込みコスト"
    `set_font(:ja, ...)` 初回は グラフィックス側でフォントデータを準備するため数十 ms 程度かかります。`on_create` の中で呼んでおくと、描画中に待ちが発生しません。

### サンプル（日本語）

```ruby
class HelloJaApp < FmrbApp
  def on_create
    clear_user_area(FmrbGfx::WHITE)
    @gfx.set_font(:ja, 12)
    @gfx.draw_text(8, 8,
                   "こんにちは、Family mruby!", FmrbGfx::BLACK)
    @gfx.present
  end
end
```

PicoRuby デモ (`/app/demo/picoruby.app.rb`) の Fonts のページで、既定のフォント、日本語の 8・12・16 画素、混在描画、拡大を切り替えて確認できます。

## 画像

画像の展開と保持は描画側で行い、描画側が読めるのは自分のファイルシステムのファイルです。このため、
画面に出す手順は 3 段階です。描画側が読める場所にファイルを置き、そこから画像を作り、描きます。

```ruby
@gfx.sync_file("/usr/share/backgrounds/bg_426x240.png")
img = @gfx.create_image("/usr/share/backgrounds/bg_426x240.png")
@gfx.draw_image(img[:id], x: 10, y: 20)
@gfx.delete_image(img[:id])
```

まとめて 1 行で書くこともできます。

```ruby
@gfx.load_image("/usr/share/backgrounds/bg_426x240.png", coord: :center)
```

| メソッド | 戻り値 / 用途 |
|---|---|
| `sync_file(path, dest: nil)` | 描画側の複製をこちらと一致させます。違うときだけ転送します (大きさと CRC32 で判定)。素材にはこれを使ってください。`file_status[:exists]` で判定すると、素材を書き換えても転送されません |
| `transfer_file(path, dest: nil)` | 無条件に転送します |
| `file_status(path)` | 描画側での `{exists:, size:}` |
| `create_image(path)` | `{id:, width:, height:}`、または `nil`。PNG、200KB 程度まで |
| `draw_image(id, x: 0, y: 0, scale_x: 1.0, scale_y: 0.0)` | 描画。`scale_y: 0.0` は「`scale_x` と同じ」の意味です |
| `draw_tile(image_id, src_x, src_y, w, h, dst_x:, dst_y:)` | SpriteImage の部分領域を canvas にスタンプします |
| `delete_image(id)` | 解放 |
| `load_image(path, coord: nil)` | 転送・作成・描画・present・解放を 1 回で。`coord:` は `[x, y]` か `:center` |

!!! note "`create_image` と `SpriteImage#load_bmp`"
    `create_image` は PNG を読み、1 枚の絵として描くためのものです。スプライトやタイルの
    素材は [`SpriteImage#load_bmp`](sprite.md#spriteimage) で読みます。3.1.0 からは、
    `load_bmp` は RGB332 の BMP に加えて PNG も読めます。BMP を `create_image` に渡しても例外にはならず、
    画面と同じ大きさの空の画像ができて何も出ません。
    [画像・アイコンファイル](../file_formats/image_formats.md) を参照してください。

### `draw_tile` の使いどころ

`SpriteInstance` を作らずに SpriteImage の一部をキャンバスに直接スタンプできます。タイルシート画像から 16x16 のセルを 1 マスずつ並べていく BG 描画に向いています。`use_transparent: true` で作った SpriteImage の透過色は描かれないので、上下レイヤを重ねた地図描画もできます。

```ruby
sheet = SpriteImage.new(@gfx, width: 64, height: 32,
                          transparent_color: 0, use_transparent: true)
sheet.load_bmp("/usr/share/sprites/test/tilesheet.bmp")
# tilesheet の (0, 0) から 16x16 を canvas の (32, 16) に描く
@gfx.draw_tile(sheet.id, 0, 0, 16, 16, dst_x: 32, dst_y: 16)
```

より高水準なラッパは [TileMap](tilemap.md) を参照。

## マスク

1bpp のマスクは、SpriteImage を転送するときに形を切り抜きます。画像から取った画素のうち、
マスクのビットが立っているところだけが書かれます。

| メソッド | |
|---|---|
| `create_mask(width, height, data)` | マスクを送って id を得ます。`data` は `ceil(width / 8) * height` バイト、各バイトは上位ビットから。1 のところが描かれます |
| `draw_image_masked(image_id, mask_id, x:, y:)` | マスク越しに転送します |
| `delete_mask(mask_id)` | 解放。まだそのマスクを使う描画があれば、その後ろに順序づけられます |

## canvas を読み返す

`get_pixel(x, y)` は RGB332 のバイトを 1 つ返します。canvas の外なら `0` です。描画側への
往復を待つので、ループの中で 1 画素ずつ呼ぶと時間がかかります。

## ハードウェアスクロール (Modern のみ)

`set_viewport(src_x, src_y, w, h)` は、アプリが描いている canvas より大きな絵の上を、
描き直さずに表示範囲を動かします。表示範囲は canvas の端で反対側に
回り込みます。表示範囲より少し大きい canvas を用意し、動いた分だけ新しく見えるタイルを
描き足すと、canvas より広いマップをスクロールできます。`clear_viewport` で、canvas 全体を
合成する状態に戻します。Retro 側はどちらの命令も無視するので、
`FmrbConst::CHIP_MODEL == "ESP32-P4"` で分けてください。

## スプライトの表示範囲を制限する


スプライトは canvas に描いた絵の上に重ねて合成されます。範囲を指定しないと、同じ canvas に
描いたウィンドウの枠やタイトルバーの上にも表示されます。

| メソッド | 用途 |
|---|---|
| `set_sprite_clip(x, y, w, h)` | この canvas のスプライトをその四角の中だけに表示する |
| `clear_sprite_clip` | canvas 全体に戻す |

四角の座標は `SpriteInstance#move` と同じもので、canvas の内側に丸められます。ウィンドウのアプリは
起動時にウィンドウの中身の範囲が設定されています。さらに狭めたいときに呼びます。

```ruby
# 上 10px を点数の帯にして、スプライトはその下だけに出す
@gfx.set_sprite_clip(0, 10,
                     @user_area_width, @user_area_height - 10)
```

## 画面をファイルに書き出す

`export_frame(path)` は、直前の `present` が画面に出した絵をファイルに書きます。書き込み先は
表示側のファイルシステムです。この呼び出し自体は present しません。`present` の後に
呼んでください。

```ruby
@gfx.present
@gfx.export_frame("/mnt/sd/shot.jpg")
```

| 機種 | |
|---|---|
| Modern | JPEG。SoC のハードウェアエンコーダで作ります。書き込み先は両側が共有するファイルシステムなので、`File.exist?` で完了が分かります |
| シミュレータ | BMP。表示側だけが見えるところに書くので、アプリからは見えません |
| Retro | 非対応。ログにその旨を出します |

## 動画 (Modern のみ)

`video_open` は JPEG のフレームを並べたファイルを canvas に流し込み、再生を操作する
オブジェクトを返します。他の機種では `nil` を返すので、アプリ側で代替に切り替えられます。

```ruby
@video = @gfx.video_open("/mnt/sd/clip.mjpg", x: 8, y: 8, fps: 15, loop: true)
if @video
  @video.play
  ...
  @video.pause
  @video.rewind
  @video.stop
end
```

| メソッド | |
|---|---|
| `width` / `height` | ファイルから分かった絵の大きさ |
| `play` / `pause` / `stop` / `rewind` | 再生の操作 |
| `status` | `0` 停止、`1` 再生中、`2` 一時停止、`3` 終了 |
| `playing?` / `finished?` | 再生中か / 終了したか |

canvas の他の場所に描いた絵はそのまま残ります。再生中は絵の四角の中には描かないでください。
同時に再生できる動画は 1 本です。

## 合成領域の指定 (`set_composite_regions`)


```ruby
@gfx.set_composite_regions([
  {dst_x: 0,   dst_y: 0,   w: 4, h: 4, transparent: true},   # 左上の丸み
  {dst_x: w-4, dst_y: 0,   w: 4, h: 4, transparent: true},   # 右上
  {dst_x: 0,   dst_y: 4,   w: w, h: h - 8, transparent: false},  # 中央は不透明
  # ...
])
```

キャンバスの どの矩形をどう合成するか（透過モード / 不透明モード）を指定するパフォーマンス用 API。丸角ウィンドウなど、角だけ透過させて中央を高速 memcpy パスで合成したいときに使います。最大 8 領域。`nil` か `[]` を渡すとクリア。

通常は `.toml` の `rounded_corners` フラグ（[アプリ設定 ▸ rounded_corners](../file_formats/app_toml.md)）でシステム側が設定します。

## NTSC 出力調整（Retro のみ）

| メソッド | 用途 | 範囲 |
|---|---|---|
| `set_output_level(level)` | 輝度全体 | 0..255 |
| `set_chroma_level(level)` | 彩度（カラーバースト振幅） | 0..255 |

CRT モニタでの色調整に使います（[NTSCテスト](../getting_started/default_apps.md#機種に依存するアプリ) のサンプル参照）。

## サンプル: 図形を並べる

```ruby
class ShapesApp < FmrbApp
  def on_create
    clear_user_area(FmrbGfx::WHITE)
    x = 5
    y = 5
    @gfx.fill_rect(x, y, 30, 20, FmrbGfx::RED)
    @gfx.fill_circle(x + 60, y + 10, 10, FmrbGfx::GREEN)
    @gfx.draw_round_rect(x + 90, y, 30, 20, 4, FmrbGfx::BLUE)
    @gfx.draw_text(x, y + 30, "Shapes",
                   FmrbGfx::BLACK)
    @gfx.present
  end

  def on_update
    500
  end
end
```

## 注意事項

!!! warning "描画は present でまとめる"
    高頻度に呼び出される `on_update` 内では、複数の描画コマンドの後に 1 回だけ `present` を呼ぶのが推奨です。コマンドごとに `present` すると UART 帯域を圧迫します。

!!! warning "描画領域の中に描く"
    `0..@user_area_width`、`0..@user_area_height` の範囲内で描画してください。枠のあるウィンドウで下端や右端を越えると枠線を上書きします。

## 関連

- スプライト・タイルマップは [Sprite](sprite.md)
- 動的な GUI を効率化する `GfxBlock` も [Sprite](sprite.md#gfxblock) に説明があります

<!-- BEGIN class reference links (generated by fmruby-core tools/ti/gen_site.rb; do not edit) -->
**クラスリファレンス:** [`FmrbGfx`](reference/FmrbGfx.md)、[`FmrbText`](reference/FmrbText.md)、[`FmrbVideo`](reference/FmrbVideo.md)
<!-- END class reference links -->
