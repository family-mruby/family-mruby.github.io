# FmrbGfx::Camera3D

3D を見るカメラ

使い方は [描画](../fmrb_gfx.md) のページにあります。

カメラは +z の向きを見る (x が右、y が上)。点 (x, y, z) は
`(cx + x * focal / z, cy - y * focal / z)` に映る (カメラから見た座標で)。角度は 1 周 1024 で、回す順は roll・pitch・yaw。値は全部整数 (Float は丸める)。FmrbGfx#draw_mesh・FmrbGfx#fill_mesh・
FmrbGfx#draw_lines3d に渡す。

## クラスメソッド

### FmrbGfx::Camera3D.new

<pre class="fmrb-sig"><code>new(
  ?x: <a href="../Integer/">Integer</a>,
  ?y: <a href="../Integer/">Integer</a>,
  ?z: <a href="../Integer/">Integer</a>,
  ?yaw: <a href="../Integer/">Integer</a>,
  ?pitch: <a href="../Integer/">Integer</a>,
  ?roll: <a href="../Integer/">Integer</a>,
  ?focal: <a href="../Integer/">Integer</a>,
  ?cx: <a href="../Integer/">Integer</a>,
  ?cy: <a href="../Integer/">Integer</a>,
  ?near: <a href="../Integer/">Integer</a>,
  ?far: <a href="../Integer/">Integer</a>,
  ?fog_near: <a href="../Integer/">Integer</a>,
  ?fog_far: <a href="../Integer/">Integer</a>,
  ?fog_color: <a href="../Integer/">Integer</a>,
  ?fog_steps: <a href="../Integer/">Integer</a>
) -&gt; FmrbGfx::Camera3D</code></pre>

カメラを作る

省略すると位置と向きは 0、focal 256、cx・cy 0、near 10、far 0 (奥の面無し)。cx・cy は描く区画の中心にする。

霧: fog_far を fog_near より大きくすると、線の色が奥行き fog_near から
fog_far にかけて fog_color (背景の色にする) へ fog_steps 段で近づく
(既定は霧なし、fog_color 0、fog_steps 8)。線の奥行きは線の中点。色はどの機種でも RGB332 の赤・緑・青をそれぞれ段にする。霧のあいだは線ごとの色で送るので、1 通に入る線が 17 本から 15 本になる。
```ruby
@cam = FmrbGfx::Camera3D.new(
  focal: 220, cx: 213, cy: 96,
  near: 12, far: 2000,
  fog_near: 300, fog_far: 1500)
```

## インスタンスメソッド

### FmrbGfx::Camera3D#move_to

<pre class="fmrb-sig"><code>move_to(<a href="../Integer/">Integer</a> x, <a href="../Integer/">Integer</a> y, <a href="../Integer/">Integer</a> z) -&gt; FmrbGfx::Camera3D</code></pre>

位置を移す

```ruby
@cam.move_to(0, 40, -100)
```

### FmrbGfx::Camera3D#turn_to

<pre class="fmrb-sig"><code>turn_to(<a href="../Integer/">Integer</a> yaw, <a href="../Integer/">Integer</a> pitch, <a href="../Integer/">Integer</a> roll) -&gt; FmrbGfx::Camera3D</code></pre>

向きを変える

```ruby
@cam.turn_to(@yaw, 0, 0)
```

### FmrbGfx::Camera3D#project

<pre class="fmrb-sig"><code>project(<a href="../Integer/">Integer</a> x, <a href="../Integer/">Integer</a> y, <a href="../Integer/">Integer</a> z) -&gt; [ <a href="../Integer/">Integer</a>, <a href="../Integer/">Integer</a> ]?</code></pre>

3D の点の画面の位置

`[sx, sy]` を返す。手前の面より手前 (カメラの後ろを含む) なら nil。描かない (当たり判定・文字の位置に)。draw_mesh と同じ計算。
```ruby
pos = @cam.project(0, 0, 300)
@gfx.draw_text(pos[0], pos[1],
  "A", FmrbGfx::WHITE) if pos
```

### FmrbGfx::Camera3D#depth

<pre class="fmrb-sig"><code>depth(<a href="../Integer/">Integer</a> x, <a href="../Integer/">Integer</a> y, <a href="../Integer/">Integer</a> z) -&gt; <a href="../Integer/">Integer</a></code></pre>

3D の点の奥行き

カメラの見る向きに測った距離 (整数)。後ろの点は負。fill_mesh を遠い形から順に呼ぶときに使う。描かない。
```ruby
@cam.depth(0, 0, 300)  #=> 300
```

### FmrbGfx::Camera3D#x

<pre class="fmrb-sig"><code>x() -&gt; <a href="../Integer/">Integer</a></code></pre>

カメラの位置 x

```ruby
@cam.x
```

### FmrbGfx::Camera3D#x=

<pre class="fmrb-sig"><code>x=(<a href="../Integer/">Integer</a> v) -&gt; <a href="../Integer/">Integer</a></code></pre>

x を変える

```ruby
@cam.x = 10
```

### FmrbGfx::Camera3D#y

<pre class="fmrb-sig"><code>y() -&gt; <a href="../Integer/">Integer</a></code></pre>

カメラの位置 y (上が +)

```ruby
@cam.y
```

### FmrbGfx::Camera3D#y=

<pre class="fmrb-sig"><code>y=(<a href="../Integer/">Integer</a> v) -&gt; <a href="../Integer/">Integer</a></code></pre>

y を変える

```ruby
@cam.y = 10
```

### FmrbGfx::Camera3D#z

<pre class="fmrb-sig"><code>z() -&gt; <a href="../Integer/">Integer</a></code></pre>

カメラの位置 z (見る向きが +)

```ruby
@cam.z
```

### FmrbGfx::Camera3D#z=

<pre class="fmrb-sig"><code>z=(<a href="../Integer/">Integer</a> v) -&gt; <a href="../Integer/">Integer</a></code></pre>

z を変える

```ruby
@cam.z = 10
```

### FmrbGfx::Camera3D#yaw

<pre class="fmrb-sig"><code>yaw() -&gt; <a href="../Integer/">Integer</a></code></pre>

左右の向き (1 周 1024、+ で右)

```ruby
@cam.yaw
```

### FmrbGfx::Camera3D#yaw=

<pre class="fmrb-sig"><code>yaw=(<a href="../Integer/">Integer</a> v) -&gt; <a href="../Integer/">Integer</a></code></pre>

yaw を変える

```ruby
@cam.yaw = 10
```

### FmrbGfx::Camera3D#pitch

<pre class="fmrb-sig"><code>pitch() -&gt; <a href="../Integer/">Integer</a></code></pre>

上下の向き (1 周 1024、+ で上)

```ruby
@cam.pitch
```

### FmrbGfx::Camera3D#pitch=

<pre class="fmrb-sig"><code>pitch=(<a href="../Integer/">Integer</a> v) -&gt; <a href="../Integer/">Integer</a></code></pre>

pitch を変える

```ruby
@cam.pitch = 10
```

### FmrbGfx::Camera3D#roll

<pre class="fmrb-sig"><code>roll() -&gt; <a href="../Integer/">Integer</a></code></pre>

傾き (1 周 1024)

+ でカメラが左に傾く (映る景色は右回りに回る)。
```ruby
@cam.roll
```

### FmrbGfx::Camera3D#roll=

<pre class="fmrb-sig"><code>roll=(<a href="../Integer/">Integer</a> v) -&gt; <a href="../Integer/">Integer</a></code></pre>

roll を変える

```ruby
@cam.roll = 10
```

### FmrbGfx::Camera3D#focal

<pre class="fmrb-sig"><code>focal() -&gt; <a href="../Integer/">Integer</a></code></pre>

焦点距離 (大きいほど望遠)

```ruby
@cam.focal
```

### FmrbGfx::Camera3D#focal=

<pre class="fmrb-sig"><code>focal=(<a href="../Integer/">Integer</a> v) -&gt; <a href="../Integer/">Integer</a></code></pre>

focal を変える

```ruby
@cam.focal = 10
```

### FmrbGfx::Camera3D#cx

<pre class="fmrb-sig"><code>cx() -&gt; <a href="../Integer/">Integer</a></code></pre>

画面の中心 x

```ruby
@cam.cx
```

### FmrbGfx::Camera3D#cx=

<pre class="fmrb-sig"><code>cx=(<a href="../Integer/">Integer</a> v) -&gt; <a href="../Integer/">Integer</a></code></pre>

cx を変える

```ruby
@cam.cx = 10
```

### FmrbGfx::Camera3D#cy

<pre class="fmrb-sig"><code>cy() -&gt; <a href="../Integer/">Integer</a></code></pre>

画面の中心 y

```ruby
@cam.cy
```

### FmrbGfx::Camera3D#cy=

<pre class="fmrb-sig"><code>cy=(<a href="../Integer/">Integer</a> v) -&gt; <a href="../Integer/">Integer</a></code></pre>

cy を変える

```ruby
@cam.cy = 10
```

### FmrbGfx::Camera3D#near

<pre class="fmrb-sig"><code>near() -&gt; <a href="../Integer/">Integer</a></code></pre>

手前の面の距離 (1 以上)

```ruby
@cam.near
```

### FmrbGfx::Camera3D#near=

<pre class="fmrb-sig"><code>near=(<a href="../Integer/">Integer</a> v) -&gt; <a href="../Integer/">Integer</a></code></pre>

near を変える

```ruby
@cam.near = 10
```

### FmrbGfx::Camera3D#far

<pre class="fmrb-sig"><code>far() -&gt; <a href="../Integer/">Integer</a></code></pre>

奥の面の距離 (0 で無し)

```ruby
@cam.far
```

### FmrbGfx::Camera3D#far=

<pre class="fmrb-sig"><code>far=(<a href="../Integer/">Integer</a> v) -&gt; <a href="../Integer/">Integer</a></code></pre>

far を変える

```ruby
@cam.far = 10
```

### FmrbGfx::Camera3D#fog_near

<pre class="fmrb-sig"><code>fog_near() -&gt; <a href="../Integer/">Integer</a></code></pre>

霧の始まる奥行き

```ruby
@cam.fog_near
```

### FmrbGfx::Camera3D#fog_near=

<pre class="fmrb-sig"><code>fog_near=(<a href="../Integer/">Integer</a> v) -&gt; <a href="../Integer/">Integer</a></code></pre>

fog_near を変える

```ruby
@cam.fog_near = 300
```

### FmrbGfx::Camera3D#fog_far

<pre class="fmrb-sig"><code>fog_far() -&gt; <a href="../Integer/">Integer</a></code></pre>

霧だけになる奥行き (0 で霧なし)

```ruby
@cam.fog_far
```

### FmrbGfx::Camera3D#fog_far=

<pre class="fmrb-sig"><code>fog_far=(<a href="../Integer/">Integer</a> v) -&gt; <a href="../Integer/">Integer</a></code></pre>

fog_far を変える

```ruby
@cam.fog_far = 1500
```

### FmrbGfx::Camera3D#fog_color

<pre class="fmrb-sig"><code>fog_color() -&gt; <a href="../Integer/">Integer</a></code></pre>

霧の色 (背景の色)

```ruby
@cam.fog_color
```

### FmrbGfx::Camera3D#fog_color=

<pre class="fmrb-sig"><code>fog_color=(<a href="../Integer/">Integer</a> v) -&gt; <a href="../Integer/">Integer</a></code></pre>

fog_color を変える

```ruby
@cam.fog_color = FmrbGfx::BLACK
```

### FmrbGfx::Camera3D#fog_steps

<pre class="fmrb-sig"><code>fog_steps() -&gt; <a href="../Integer/">Integer</a></code></pre>

霧の段の数 (1〜64)

```ruby
@cam.fog_steps
```

### FmrbGfx::Camera3D#fog_steps=

<pre class="fmrb-sig"><code>fog_steps=(<a href="../Integer/">Integer</a> v) -&gt; <a href="../Integer/">Integer</a></code></pre>

fog_steps を変える

```ruby
@cam.fog_steps = 4
```

---

*このページは fmruby-core の develop@90c2bb8f の API の型定義 (`sig/`) から自動で作っています。*
