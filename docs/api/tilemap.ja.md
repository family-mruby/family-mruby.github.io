# タイルマップ (TileSheet / TileMap)

タイルベースのマップ描画を簡単に書くためのライブラリ。RPG のような格子状の世界、敷き詰めた背景、ステージ式パズルなどに向きます。

| クラス | 役割 |
|---|---|
| `TileSheet` | タイル画像（タイルが並んだ 1 枚の PNG か BMP）をラップ。1 タイル単位で `stamp` できる |
| `TileMap` | `fmrb_map` JSON ファイルを読み込み、レイヤごとに `TileSheet#stamp` を呼んで描画 |

両クラスとも `picoruby-fmrb-app` に組み込みで、追加の `require` は不要です。

## TileSheet

タイルシート画像（連続したタイルが格子状に並んだ画像）を扱います。形式は [`SpriteImage#load_bmp`](sprite.md#spriteimage) が読むものと同じで、PNG か 8 ビットの RGB332 の BMP です。

### コンストラクタ

```ruby
TileSheet.new(gfx, path, cols:, rows: nil, tile_size: 16, source: nil)
```

| 引数 | 用途 |
|---|---|
| `gfx` | `FmrbGfx` インスタンス |
| `path` | グラフィックス側にすでに転送された絵のパス（`@gfx.sync_file` か `transfer_file` で送る） |
| `cols:` | シートの列数（タイル単位） |
| `rows:` | 行数。`nil` なら `source:` の絵のヘッダから読み、`source:` が無ければグラフィックス側のファイルの大きさから推定（8 ビットの BMP のときだけ） |
| `tile_size:` | 1 タイルのピクセル幅・高さ（既定: 16） |
| `source:` | こちら側にある元の絵 (`sync_file` で送ったもの)。ヘッダから高さを読みます。PNG で `rows:` が `nil` のときに渡します **(3.1.0 から)** |

内部で透過色 `0` の `SpriteImage` を作り、絵を `load_bmp` します。

### メソッド

| メソッド | 用途 |
|---|---|
| `stamp(index, dst_x:, dst_y:)` | タイル番号 `index`（行優先: `row * cols + col`）をキャンバスにスタンプ。`nil` や負の値は no-op（マップの空セル用） |
| `destroy` | 内部 SpriteImage を解放 |

| 属性 | 内容 |
|---|---|
| `image` | 内部 SpriteImage |
| `cols` / `rows` | タイル数 |
| `tile_size` | ピクセルサイズ |

### サンプル

```ruby
src = "/usr/share/sprites/test/tilesheet.png"
@gfx.sync_file(src, dest: "/cache/app/mymap/tilesheet.png")
sheet = TileSheet.new(@gfx, "/cache/app/mymap/tilesheet.png",
                      cols: 4, tile_size: 16, source: src)
sheet.stamp(0, dst_x: 0,  dst_y: 0)   # 0 番目のタイルを左上に
sheet.stamp(5, dst_x: 16, dst_y: 0)   # 5 番目のタイルを右に
```

## TileMap

地図のファイルを読み込み、レイヤごとにタイルを敷き詰めます。

### コンストラクタ

```ruby
TileMap.new(path)
```

`path` は core 側 (内蔵 flash) のパスです。グラフィックス側ではないことに注意してください。
読める形式は 2 つあり、先頭 4 バイトでどちらかを判別します。

| 形式 | |
|---|---|
| `.map.bin` | 詰めた形。1 タイル 1 バイトで、解析せずそのまま読みます |
| `.json` | 下記の `fmrb_map` v1 JSON |

端末では詰めた形を使ってください。地図の読み込みは以前 JSON の解析で、大きな地図では
1 分近くかかっていました。詰めた形は解析ではなく読み取りなので、同じ地図が数十ミリ秒で
出てきます。JSON は人が読めて差分も取れるので、リポジトリに置くのはこちらにして、
詰めた形を隣に書き出すとよいでしょう。

ファイルでなく String から作るときは `TileMap.from_bytes(data)` です。中身は同じ 2 つの形式のどちらかです
**(3.6.0 から)**。

### メソッド

| メソッド | 用途 |
|---|---|
| `render(sheet, origin_x:, origin_y:, max_cols: nil, max_rows: nil)` | 全レイヤを描画。`origin_*` は左上タイルの描画位置。`max_cols/rows` で表示範囲をクリップ（マップが画面より大きいときのビューポート用） |
| `render_view(sheet, origin_x:, origin_y:, view_x:, view_y:, view_w:, view_h:)` | 表示範囲にかかるタイルだけを、タイル未満のずれも含めて描きます。`origin_*` は表示範囲の左上が canvas のどこに来るか、`view_x` / `view_y` はその左上を地図全体の画素座標で表したものです。スクロールする世界はこれを使います |
| `tile_at(x, y, layer: 0)` | そのタイル座標のタイル番号。範囲外や空なら `nil` |
| `walkable?(x, y)` | そこが `walkable_tiles` に入っているか。範囲外は `false` |
| `event_at(x, y)` | タイル座標 (x, y) のイベント Hash を返す。なければ `nil` |
| `set_tile(x, y, id, layer: 0)` | そのマスのタイルを変える。`nil` で空にする。`TileRing` で出しているときは `ring.invalidate(x, y)` も呼ぶ **(3.6.0 から)** |

| 属性 | 内容 |
|---|---|
| `width` / `height` | マップの幅・高さ（タイル単位） |
| `tile_size` | 1 タイルのピクセルサイズ |
| `tilesheet_path` | 使用するタイルシートのパス |
| `tilesheet_cols` | タイルシートの列数 |
| `layers` | レイヤ配列 |
| `events` | イベント配列 |

### サンプル

```ruby
map = TileMap.new("/app/game/rpg_demo/world.map.json")
# シートは map.tilesheet_path / map.tilesheet_cols を使って構築
sheet = TileSheet.new(@gfx, map.tilesheet_path, cols: map.tilesheet_cols)

# 11x11 タイル分のビューポートに描画
map.render(sheet, origin_x: 16, origin_y: 16, max_cols: 11, max_rows: 11)
@gfx.present
```

## fmrb_map JSON 形式 (v1)

```json
{
  "format": "fmrb_map",
  "version": 1,
  "width": 20,
  "height": 15,
  "tile_size": 16,
  "tilesheet": "/usr/share/sprites/test/tilesheet.png",
  "tilesheet_cols": 4,
  "layers": [
    { "name": "ground", "data": [[0, 0, 1, ...], [...], ...] },
    { "name": "objects", "data": [[null, null, 5, ...], [...], ...] }
  ],
  "events": [
    { "x": 4, "y": 6, "kind": "talk", "text": "こんにちは" }
  ]
}
```

| キー | 内容 |
|---|---|
| `format` | 固定で `"fmrb_map"` |
| `version` | 1 |
| `width` / `height` | マップサイズ（タイル単位） |
| `tile_size` | 1 タイルピクセル数 |
| `tilesheet` | 使用するシートの グラフィックス側パス |
| `tilesheet_cols` | シートの列数 |
| `layers[]` | 各レイヤ。`data` は 2次元配列（`[row][col]` → タイル番号、`null` で空） |
| `events[]` | 任意イベント。`event_at(x, y)` で取得 |

## マップを作るツール

タイルシートとマップは Web ツール で作成できます（`fmruby-core/tools/web/` に同梱）:

- スプライトエディタ: 16x16 RGB332 タイルを並べた BMP を作る
- マップエディタ: タイル配置 + イベント編集 → 詰めた `.map.bin` か `fmrb_map` JSON で書き出し。読み込みは両方に対応

`ruby web_server.rb` で起動して `http://localhost:8080` から使えます（[コンソール](../tools/console.md) と同じサーバ）。

## サンプル: 簡単な RPG

`/app/game/rpg_demo/` に完全な RPG デモがあります。フルスクリーンで:

- 左 176x176（11x11 タイル）: `TileMap` + `TileSheet` で描画したフィールド
- 右 128x240: プレイヤー座標 / 直前イベントの表示パネル
- プレイヤーは別の絵（16x16）を `SpriteInstance` で矢印キー / D-pad 操作

このディレクトリには `.app.rb` / `.app.toml` と一緒に `world.png`、`world.map.json`、プレイヤーの絵 (`player_<向き>_<n>.png`) が同梱されています。ランチャーは 3 階層スキャン で `/app/<category>/<bundle>/*.app.toml` も拾うので、アプリと一緒にアセットを置けます。

## 関連

- [FmrbGfx ▸ `draw_tile`](fmrb_gfx.md#画像) — 低レベルなタイル描画 API
- [Sprite](sprite.md) — SpriteImage / SpriteInstance / GfxBlock
- [アプリ設定 (.toml)](../file_formats/app_toml.md) — アプリ単位の設定

<!-- BEGIN class reference links (generated by fmruby-core tools/ti/gen_site.rb; do not edit) -->
**クラスリファレンス:** [`TileSheet`](reference/TileSheet.md)、[`TileMap`](reference/TileMap.md)、[`TileRing`](reference/TileRing.md)
<!-- END class reference links -->
