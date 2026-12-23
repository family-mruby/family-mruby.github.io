# SpriteInstance

画面に置いた一つのうごく絵

使い方は [スプライト](../sprite.md) のページにあります。

位置と、何枚目を見せるかを持つ。

## クラスメソッド

### SpriteInstance.new

<pre class="fmrb-sig"><code>new(<a href="../FmrbGfx/">FmrbGfx</a> gfx, untyped images) -&gt; SpriteInstance</code></pre>

絵を画面に置く

images には SpriteImage を一枚渡すか、パラパラ漫画のように配列で何枚も渡します。何枚も渡したときは `frame=` で何枚目を見せるかを決められます。こまは Modern 16 枚・Retro 8 枚まで
(sim は模した機種の数)。超えると ArgumentError
(`frame_count 9 > 8 (Retro)`)。

```ruby
img = SpriteImage.new(gfx, width: 16, height: 16)
img.load_bmp("/app/img/player.png")
sp = SpriteInstance.new(gfx, img, x: 40, y: 80)
sp.move(48, 80)
```

## インスタンスメソッド

### SpriteInstance#id

<pre class="fmrb-sig"><code>id() -&gt; <a href="../Integer/">Integer</a></code></pre>

この置いた絵の番号

```ruby
sp.id
```

### SpriteInstance#move

<pre class="fmrb-sig"><code>move(<a href="../Integer/">Integer</a> x, <a href="../Integer/">Integer</a> y) -&gt; void</code></pre>

置いた絵を動かす

動かしたあとは **`gfx.present` が要る** — 合成はそのときに走る。
```ruby
sp.move(48, 80)
gfx.present
```

### SpriteInstance#destroy

<pre class="fmrb-sig"><code>destroy() -&gt; void</code></pre>

この絵を片づける

```ruby
sp.destroy
```

### SpriteInstance#visible=

<pre class="fmrb-sig"><code>visible=(bool v) -&gt; void</code></pre>

見せるか隠すか

```ruby
sp.visible = false
```

### SpriteInstance#frame=

<pre class="fmrb-sig"><code>frame=(<a href="../Integer/">Integer</a> index) -&gt; void</code></pre>

何枚目の絵を見せるか (0 が 1 枚目)

何枚も渡して置いたときに、パラパラ漫画のこまを選ぶ。
```ruby
sp.frame = (sp.x / 4) % 2
```

### SpriteInstance#source_rect=

<pre class="fmrb-sig"><code>source_rect=(<a href="../Array/">Array</a>[<a href="../Integer/">Integer</a>]? rect) -&gt; void</code></pre>

絵の一部の矩形だけを出す (nil で全体)

[x, y, w, h] を渡すと、今のこまの絵のうちその矩形だけを、置いた位置に出す。人の 4 向き × 2 歩を 1 枚のシートに並べ、歩くたびに矩形を替えると、絵 1 枚・こま 1 枚で済む (絵とこまの上限に当たらない)。矩形は絵の中に切る。nil で絵の全体に戻る。`width`・`height` は矩形の大きさになる。合成は次の `gfx.present` で走る。
```ruby
sp = SpriteInstance.new(gfx, sheet,
       x: 40, y: 80)
sp.source_rect = [16 * step,
  16 * dir, 16, 16]
```

### SpriteInstance#source_rect

<pre class="fmrb-sig"><code>source_rect() -&gt; <a href="../Array/">Array</a>[<a href="../Integer/">Integer</a>]?</code></pre>

出している矩形 (無ければ nil)

```ruby
r = sp.source_rect
```

### SpriteInstance#z=

<pre class="fmrb-sig"><code>z=(<a href="../Integer/">Integer</a> z) -&gt; void</code></pre>

重なりの順 (z) を変える。大きいほど手前

置いたときの `z:` を後から変える。次の `gfx.present` の合成から新しい順で重なる。見下ろしの地図で人の足元の y を z にすると、下にいる人が手前になる。同じ z どうしの順は決まっていない (重なる物には違う z を)。
z は -32768〜32767 (外れると ArgumentError)。
```ruby
sp.z = sp.y + sp.height
gfx.present
```

### SpriteInstance#z

<pre class="fmrb-sig"><code>z() -&gt; <a href="../Integer/">Integer</a></code></pre>

今の z

```ruby
sp.z = sp.z + 1
```

### SpriteInstance#visible?

<pre class="fmrb-sig"><code>visible?() -&gt; bool</code></pre>

見えているか

```ruby
sp.visible = !sp.visible?
```

### SpriteInstance#x

<pre class="fmrb-sig"><code>x() -&gt; <a href="../Integer/">Integer</a></code></pre>

今の x (Window の中)

```ruby
sp.move(sp.x + 4, sp.y)
```

### SpriteInstance#y

<pre class="fmrb-sig"><code>y() -&gt; <a href="../Integer/">Integer</a></code></pre>

今の y (Window の中)

```ruby
sp.move(sp.x, sp.y + 4)
```

### SpriteInstance#width

<pre class="fmrb-sig"><code>width() -&gt; <a href="../Integer/">Integer</a></code></pre>

幅 (1 枚目の絵か、出している矩形)

```ruby
right = sp.x + sp.width
```

### SpriteInstance#height

<pre class="fmrb-sig"><code>height() -&gt; <a href="../Integer/">Integer</a></code></pre>

高さ (1 枚目の絵か、出している矩形)

```ruby
bottom = sp.y + sp.height
```

---

*このページは fmruby-core の develop@d378a1c5 の API の型定義 (`sig/`) から自動で作っています。*
