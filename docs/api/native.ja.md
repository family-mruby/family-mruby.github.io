# 数値計算を機械語にする (`# @native`)

Modern の端末 (ESP32-P4) では、印を付けたメソッドを、アプリの起動時に端末が機械語にします
**(3.8.0 から)**。C コンパイラもパソコンも要りません。印はコメントなので、Retro・シミュレータ・
ブラウザ版・Linux 版では、同じファイルがふつうの Ruby として動きます。

```ruby
class Ship
  # @rbs @x: Array[int32]
  # @rbs @vx: Array[int32]

  # @native
  #: (int32) -> void
  def step(n)
    i = 0
    while i < n
      @x[i] += @vx[i]
      i += 1
    end
  end
end
```

- `def` のすぐ上に、`# @native` と、型を書いた `#:` の行を置きます。
- メソッドが使うインスタンス変数の型は、クラスの中に `# @rbs @名前: 型` で書きます。
- ローカル変数の型は、最初の代入で決まります。整数は `int32`、小数は `float32` です。

## 使える型

| 型 | |
|---|---|
| `int32` | ふつうの整数 |
| `uint32` | 0〜4,294,967,295。ハッシュや乱数に |
| `int64` | mruby の整数と同じ幅。`int32` より遅い |
| `float32` | 単精度の小数。`Float` とは書けません |
| `bool` | |
| `Array[int32]`・`Array[int64]`・`Array[float32]`・`Array[bool]` | mruby の配列をその場で読み書きします |
| `String` | バイト列。`getbyte`・`setbyte`・`bytesize` だけ |
| `void` | 返り値だけ。Ruby には `nil` が返ります |

## 効く所と効かない所

効くのは、整数・小数とその配列のループに時間がかかるメソッドです。迷路の視線の計算、粒子、
FFT、フィルタなどです。

効かないのは次のものです。

- 数回の計算で終わる短いメソッド。呼び出しの手間は変わらないので、速くならないか、遅くなります
- 描画・ファイル・文字列・ハッシュ・ブロックに時間がかかる処理。印を付けたメソッドの中には書けません

機械語にするのは起動のたびなので、その分だけ起動が延びます。

## 守ること

- 値が型に収まらないと、結果が黙って変わることはなく、例外になります。式の途中は 64 ビットで計算し、
  変数や配列に入れるときに確認します。
- 機械語にできない書き方のメソッドは、Ruby のまま動きます。起動時のシリアルログに
  メソッドの数と理由が出ます (リリースのファームでは `/etc/system_conf.toml` の
  [`uart_log`](../file_formats/system_conf.md#システム) を `"all"` にします)。
- 使える文と式は、
  [言語の説明 (英語)](https://github.com/family-mruby/mruby-pico-aot/blob/main/doc/language.md) にあります。

## アプリごとに止める

`.app.toml` に書くと、そのアプリの印を無視して、すべて Ruby で動かします。結果を比べたいときに使います。

```toml
native = "off"
```

## 関連

- [mruby-pico-aot](https://github.com/family-mruby/mruby-pico-aot) (この機能の gem。測定の結果もあります)
- [アプリ設定ファイル](../file_formats/app_toml.md)
