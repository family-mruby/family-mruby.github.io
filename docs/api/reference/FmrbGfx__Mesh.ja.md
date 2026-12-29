# FmrbGfx::Mesh

3D の形 (点と線の表)

使い方は [描画](../fmrb_gfx.md) のページにあります。

作るときに一度だけ数を確認して、本体の C の配列の形 (アプリの VM の中)
に写す。外接球 (形を囲む球) と面の向きもこのときに 1 回だけ求める。毎フレーム作り直さない。線で描くのは FmrbGfx#draw_mesh、塗るのは
FmrbGfx#fill_mesh。

## クラスメソッド

### FmrbGfx::Mesh.new

<pre class="fmrb-sig"><code>new(
  <a href="../Array/">Array</a>[<a href="../Integer/">Integer</a>] points,
  <a href="../Array/">Array</a>[<a href="../Integer/">Integer</a>] edges,
  ?(<a href="../Integer/">Integer</a> | <a href="../Array/">Array</a>[<a href="../Integer/">Integer</a>])? color,
  ?faces: <a href="../Array/">Array</a>[<a href="../Array/">Array</a>[<a href="../Integer/">Integer</a>]]?,
  ?face_colors: (<a href="../Integer/">Integer</a> | <a href="../Array/">Array</a>[<a href="../Integer/">Integer</a>])?
) -&gt; FmrbGfx::Mesh</code></pre>

点と線から形を作る

points は `[x, y, z, ...]` の整数 (点 1 つに 3 つ)、edges は
`[a, b, ...]` の点の番号の組 (線 1 本に 2 つ)。color は 1 つ (省略すると白) か、線ごとの配列。点の数と線の数の上限は FmrbGfx.draw_lines_max。数が合わない・番号が点の外・上限を超えたときは ArgumentError。
Float は整数に丸める。

faces: は面の表 (面ごとに 3 つ以上の点の番号の配列)。点は、面を表から見て画面の上で左回り (反時計回り) の順に並べる。渡すと、裏を向いた面だけにある線を描かない (両側に面のある線は両方が裏のとき、片側だけの線はその面が裏のとき)。どの面の辺でもない線はいつも描く。面の数の上限も FmrbGfx.draw_lines_max。FmrbGfx#fill_mesh はこの面を塗る。色は
face_colors: (1 つか面ごとの配列)、省略すると color。塗るだけなら edges は
`[]` でよい。
```ruby
sq = FmrbGfx::Mesh.new(
  [0, 0, 0, 40, 0, 0, 40, 40, 0],
  [0, 1, 1, 2, 2, 0], FmrbGfx::RED,
  faces: [[0, 1, 2]])
```

## インスタンスメソッド

### FmrbGfx::Mesh#point_count

<pre class="fmrb-sig"><code>point_count() -&gt; <a href="../Integer/">Integer</a></code></pre>

点の数

```ruby
sq.point_count  #=> 3
```

### FmrbGfx::Mesh#line_count

<pre class="fmrb-sig"><code>line_count() -&gt; <a href="../Integer/">Integer</a></code></pre>

線の数

```ruby
sq.line_count  #=> 3
```

### FmrbGfx::Mesh#face_count

<pre class="fmrb-sig"><code>face_count() -&gt; <a href="../Integer/">Integer</a></code></pre>

面の数 (faces: の数、無ければ 0)

```ruby
sq.face_count  #=> 1
```

---

*このページは fmruby-core の develop@90c2bb8f の API の型定義 (`sig/`) から自動で作っています。*
