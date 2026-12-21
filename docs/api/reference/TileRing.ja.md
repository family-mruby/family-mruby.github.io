# TileRing

見えている周りだけを描き直す仕組み

使い方は [タイルマップ](../tilemap.md) のページにあります。

広い地図を軽く動かすための仕組み。

## クラスメソッド

### TileRing.new

<pre class="fmrb-sig"><code>new(
  <a href="../TileMap/">TileMap</a> map,
  <a href="../TileSheet/">TileSheet</a> sheet,
  tiles_w: <a href="../Integer/">Integer</a>,
  tiles_h: <a href="../Integer/">Integer</a>,
  ?clear_color: <a href="../Integer/">Integer</a>?
) -&gt; TileRing</code></pre>

動かすための入れ物を作る

画面より少し大きい canvas を輪のように使い、**新しく見えた列だけ**を描き足して広い世界をずらす。見せるのは `FmrbGfx#set_viewport` で、
**それが効く所だけで使う** (効く所と分け方は set_viewport の説明)。
**`tiles_w:` と `tiles_h:` は必須** (輪にする canvas の大きさ。タイルの数で、見える数 + 1 以上にする)。マスを押す前に `clear_color:` (RGB332、省略すると 0 = 作ったばかりの
canvas の色) で塗るので、透ける画素や地図の外のマスに前の絵が残らない。
nil で塗らない (押す命令が 1 マスに 1 つ減る)。
```ruby
ring = TileRing.new(map, sheet,
  tiles_w: 12, tiles_h: 12)
```

## インスタンスメソッド

### TileRing#buf_w

<pre class="fmrb-sig"><code>buf_w() -&gt; <a href="../Integer/">Integer</a></code></pre>

入れ物の横幅 (ドット)

```ruby
w = ring.buf_w
```

### TileRing#buf_h

<pre class="fmrb-sig"><code>buf_h() -&gt; <a href="../Integer/">Integer</a></code></pre>

入れ物の高さ (ドット)

```ruby
h = ring.buf_h
```

### TileRing#ensure_view

<pre class="fmrb-sig"><code>ensure_view(
  <a href="../Integer/">Integer</a> view_x,
  <a href="../Integer/">Integer</a> view_y,
  <a href="../Integer/">Integer</a> view_w,
  <a href="../Integer/">Integer</a> view_h
) -&gt; bool</code></pre>

見えてきたところを描き足す

**毎フレーム、動かしたあとに呼ぶ**。新しく見えた列だけを押すので、少し動いたときは何もしない。何か描いたら true で、そのとき輪の canvas を present しないと画面に出ない。
```ruby
ring.ensure_view(@cam_x, @cam_y,
                 320, 240)
```

### TileRing#invalidate

<pre class="fmrb-sig"><code>invalidate(<a href="../Integer/">Integer</a> x, <a href="../Integer/">Integer</a> y) -&gt; void</code></pre>

そのマスを次に押し直す

**升目の座標** (地図のマス)。`TileMap#set_tile` の後に呼ぶ。次の
`ensure_view` が、見えていればそのマスを押し直して true を返す
(そのとき present する)。輪に無いマスなら何もしない。
```ruby
map.set_tile(x, y, DOOR_OPEN)
ring.invalidate(x, y)
```

### TileRing#invalidate_all

<pre class="fmrb-sig"><code>invalidate_all() -&gt; void</code></pre>

見えているマスを全部押し直す

水の絵を替えたときなど、多くのマスが変わったときに。次の `ensure_view` で見えている全部を押す。
```ruby
ring.invalidate_all
```

---

*このページは fmruby-core の develop@b8eca141 の API の型定義 (`sig/`) から自動で作っています。*
