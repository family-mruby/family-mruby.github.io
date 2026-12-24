# スプライト (SpriteImage / SpriteInstance / GfxBlock)

スプライト・タイルマップ系の API をまとめたページです。

| クラス | 役割 |
|---|---|
| `SpriteImage` | スプライトの画像バッファ（再利用可能なピクセルデータ） |
| `SpriteInstance` | 画面に配置されるスプライトインスタンス（位置、フレーム、可視） |
| `GfxBlock` | 描画コマンド列を グラフィックス側にバイトコードとしてキャッシュ し、可変パラメータだけを再送信する仕組み |

!!! warning "`@gfx.present` を呼ぶ"
    `SpriteInstance#move`・`visible=`・`frame=` の後は `@gfx.present` を呼んで ください。スプライトの合成 (composite) は `present` のタイミングで実行されます。

スプライトは canvas に描いた絵の上に合成されるので、ウィンドウのアプリでは最初からウィンドウの中身の
範囲に閉じ込められています。そうしないと自分のタイトルバーの上にはみ出すためです。
さらに狭めたいときは
[スプライトを四角の中に閉じ込める](fmrb_gfx.md#スプライトを四角の中に閉じ込める) を
参照してください。

## スプライトのデータ構造イメージ

![スプライトのデータ構造イメージ](../images/sprite.png)

## SpriteImage

画像バッファを保持するクラスです。`SpriteInstance` から参照されます。

### コンストラクタ

```ruby
SpriteImage.new(gfx,
                width:,
                height:,
                transparent_color: 0,
                use_transparent: false)
```

| 引数 | 説明 |
|---|---|
| `gfx` | 親の `FmrbGfx` インスタンス |
| `width:` / `height:` | ピクセル単位 |
| `transparent_color:` | 透過色のキー（RGB332） |
| `use_transparent:` | `true` のとき `transparent_color` を透明として描画 |

### メソッド

| メソッド | 用途 |
|---|---|
| `set_target` | 以降の `@gfx.fill_rect` などをこの画像に描画 |
| `reset_target` | 描画先を画面キャンバスに戻す |
| `draw { |gfx| ... }` | ブロック内のみこの画像を描画先にする糖衣 |
| `load_bmp(path)` | 絵を画像へ読み込み。PNG か RGB332 の BMP で、先頭のバイトで見分けます（グラフィックス側でデコード、高速）。PNG は 3.1.0 から |
| `destroy` | リソース解放 |

| 属性 | 内容 |
|---|---|
| `id` | スプライト画像 ID |
| `width` / `height` | サイズ |

### サンプル

```ruby
img = SpriteImage.new(@gfx, width: 32, height: 32,
                       transparent_color: 0, use_transparent: true)
img.draw do |g|
  g.fill_rect(0, 0, 32, 32, FmrbGfx::BLACK)  # 透過扱い
  g.fill_circle(16, 16, 12, FmrbGfx::RED)
end
```

### 素材の読み込み

`load_bmp` を解くのは描画側で、描画側は自分のファイルシステムしか読めません。つまり、
先にそちらへファイルを置く必要があります。`sync_file` がそれをします。中身が同じなら
写さないので、毎回起動時に呼んでも大した費用にはなりません。

```ruby
SRC   = "/usr/share/sprites/flappy"
CACHE = "/cache/app/flappy"

img = SpriteImage.new(@gfx, width: 16, height: 16,
                      transparent_color: 0, use_transparent: true)
@gfx.sync_file("#{SRC}/bird_body.png", dest: "#{CACHE}/bird_body.png")
img.load_bmp("#{CACHE}/bird_body.png")
```

同梱の素材は `/usr/share/sprites/<アプリ名>/` にあります。`rpg_demo` のように自分の
ディレクトリを持つアプリは、コードの隣に素材を置いています。どちらの場合も写す先は
`/cache` で、ここはシステムが作り直します。

ファイルは PNG か 8 ビットの BMP です。PNG の色は、赤・緑・青の上位 3/3/2 ビットを残して
RGB332 になります。アルファは透明になりません。透明にするのは画像の `transparent_color` です。
BMP の並んでいるバイトはパレットの番号ではなく RGB332 の色そのものです。同梱の素材は小さな
パレットの PNG です (3.1.0 から。3.0.0 は BMP だけを読みます)。1 枚の絵として描くものは
もう 1 つの入口 [`FmrbGfx#create_image`](fmrb_gfx.md#画像) を使います。
[画像・アイコンファイル](../file_formats/image_formats.md) も参照してください。

## いくつまで置けるか

画像も配置も、アプリごとではなく本体のものです。どのアプリも同じ枠を分け合います。

| | Modern | Retro |
|---|---|---|
| `SpriteImage` | 256 | 64 |
| `SpriteInstance` | 320 | 128 |

1 つの配置が持てるコマ数は、Modern が 16、Retro が 8 までです。

## SpriteInstance

画面上のスプライト位置・アニメーションを管理します。

### コンストラクタ

```ruby
SpriteInstance.new(gfx,
                   images,    # SpriteImage または Array
                   x:, y:,
                   z: 0)
```

`images` に複数の `SpriteImage` を渡すとアニメーションフレームになります。

### メソッド

| メソッド | 用途 |
|---|---|
| `move(x, y)` | 位置を変更 |
| `visible = bool` | 表示／非表示 |
| `frame = index` | アニメーションフレーム番号 |
| `z = 値` | 重なりの順番を変える。大きい方が前 **(3.6.0 から)** |
| `source_rect = [x, y, w, h]` | 画像の一部だけを出す。`nil` で全体に戻す **(3.6.0 から)** |
| `destroy` | リソース解放 |

上から見た地図では、足もとの y を z にすると、手前の人が前に出ます。歩く絵を 1 枚にまとめて
`source_rect` で切り替えれば、画像も配置も 1 つで済みます。

```ruby
hero.source_rect = [16 * step, 16 * dir, 16, 16]
hero.z = hero.y + hero.height
@gfx.present
```

### サンプル: アニメーションするスプライト

```ruby
class SpriteApp < FmrbApp
  def on_create
    frames = []
    3.times do |i|
      img = SpriteImage.new(@gfx, width: 16, height: 16,
                              transparent_color: 0, use_transparent: true)
      img.draw do |g|
        g.fill_rect(0, 0, 16, 16, FmrbGfx::BLACK)
        g.fill_circle(8, 8, 4 + i * 2, FmrbGfx::YELLOW)
      end
      frames << img
    end
    @sprite = SpriteInstance.new(@gfx, frames,
                                  x: 50,
                                  y: 30, z: 1)
    @frame = 0
  end

  def on_update
    @frame = (@frame + 1) % 3
    @sprite.frame = @frame
    @gfx.present  # 重要
    150
  end
end
```

## GfxBlock

繰り返し再描画する UI（ウィンドウ枠、スクロールバーのつまみ、HUD 等）を高速化するための ブロックバイトコード です。

仕組み:

1. 渡したブロックを 2 回評価して、変化する整数引数を「レジスタ」として検出
2. 描画コマンド列を グラフィックス側にコンパイル・キャッシュ
3. `draw(kwargs)` 呼び出しでは 変化したレジスタの値だけを送信して再実行

これにより、毎フレーム数十個の描画コマンドを送るより遥かに省帯域になります（`FmrbApp` 自身がウィンドウ枠の描画にこれを使っています）。

### 制約

| 制約 | 内容 |
|---|---|
| ブロックは 同じ命令列 を出す必要あり | `if` で命令数を変えるのは不可。ループ内の固定回数は OK |
| String 引数は固定 | `draw_text` の文字列は `new` 時に固定される |
| Integer / Float のみ kwargs にできる | `Boolean` は不可 |
| 最大 16 レジスタ | 可変パラメータの総数 |
| ペイロード上限 | コンパイル後 220 バイト （UART 単一フレーム制限） |

### 利用可能な描画 DSL

| メソッド | シグネチャ |
|---|---|
| `clear(color)` | – |
| `draw_rect` / `fill_rect` | `(x, y, w, h, color)` |
| `draw_round_rect` / `fill_round_rect` | `(x, y, w, h, r, color)` |
| `draw_line` | `(x0, y0, x1, y1, color)` |
| `fill_circle` | `(x, y, r, color)` |
| `draw_text` | `(x, y, str, color)` （`str` は固定文字列） |

### サンプル: バッテリーゲージ

```ruby
class BatteryGauge < FmrbApp
  def on_create
    x = 5
    y = 5
    @gauge = GfxBlock.new(@gfx, fill: 50) do |r, fill:|
      r.draw_rect(x, y, 60, 12, FmrbGfx::WHITE)
      r.fill_rect(x + 1, y + 1, fill, 10, FmrbGfx::GREEN)
    end
    @level = 50
  end

  def on_update
    @level = (@level + 5) % 60
    @gauge.draw(fill: @level)
    @gfx.present
    300
  end

  def on_destroy
    @gauge.destroy if @gauge
  end
end
```

### 例外

| 例外 | 発生条件 |
|---|---|
| `GfxBlock::StructureError` | 1 回目と 2 回目の評価で命令列が異なる |
| `GfxBlock::TooManyRegsError` | 可変パラメータ数が 17 個以上 |
| `GfxBlock::UnsupportedKwargError` | kwarg に `Integer` / `Float` / `String` 以外を渡した |
| `GfxBlock::PayloadTooLargeError` | コンパイル後ペイロードが 220 バイト超 |

!!! tip "GfxBlock を使うべき場面"
    - 毎フレーム同じ構造の図形を描く（HUD、バー、フレーム等）
    - 可変なのは座標や色だけで命令列は固定
    - 1 回の `present` で大量の描画コマンドを送りたい

    対して、形が変わる UI や条件分岐の多い描画では普通の `FmrbGfx` メソッドを使います。

<!-- BEGIN class reference links (generated by fmruby-core tools/ti/gen_site.rb; do not edit) -->
**クラスリファレンス:** [`SpriteImage`](reference/SpriteImage.md)、[`SpriteInstance`](reference/SpriteInstance.md)、[`GfxBlock`](reference/GfxBlock.md)、[`FmrbHitMask`](reference/FmrbHitMask.md)
<!-- END class reference links -->
