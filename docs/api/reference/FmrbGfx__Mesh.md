# FmrbGfx::Mesh

A 3D shape: its points and the lines between them

How to use it: [Drawing](../fmrb_gfx.md).

Checked once when made and copied into the packed form the firmware's C
reads (in the app's VM); its bounding sphere and its faces' planes are
worked out then, once. Make it once, not every frame. Drawn as
lines with FmrbGfx#draw_mesh, filled with FmrbGfx#fill_mesh.

## Class methods

### FmrbGfx::Mesh.new

<pre class="fmrb-sig"><code>new(
  <a href="../Array/">Array</a>[<a href="../Integer/">Integer</a>] points,
  <a href="../Array/">Array</a>[<a href="../Integer/">Integer</a>] edges,
  ?(<a href="../Integer/">Integer</a> | <a href="../Array/">Array</a>[<a href="../Integer/">Integer</a>])? color,
  ?faces: <a href="../Array/">Array</a>[<a href="../Array/">Array</a>[<a href="../Integer/">Integer</a>]]?,
  ?face_colors: (<a href="../Integer/">Integer</a> | <a href="../Array/">Array</a>[<a href="../Integer/">Integer</a>])?
) -&gt; FmrbGfx::Mesh</code></pre>

Make a shape from points and lines

points is `[x, y, z, ...]` (three a point), edges `[a, b, ...]` (two
point numbers a line). color is one color (white when left out) or an
Array with one a line. The most points and lines are
FmrbGfx.draw_lines_max. Counts that do not match, a number past the
points, or too many raise ArgumentError. A Float is rounded.

faces: lists the faces (an Array of three or more point numbers each),
their points going counter-clockwise on the screen when the face is
seen from its front. With them, a line only on faces turned away is not
drawn (a line between two faces when both are, a line on one face when
that one is). A line on no face is always drawn. The most faces is
FmrbGfx.draw_lines_max too. FmrbGfx#fill_mesh fills these faces, with
face_colors: (one color, or an Array with one a face; color when left
out). For a shape that is only filled, edges can be `[]`.
```ruby
sq = FmrbGfx::Mesh.new(
  [0, 0, 0, 40, 0, 0, 40, 40, 0],
  [0, 1, 1, 2, 2, 0], FmrbGfx::RED,
  faces: [[0, 1, 2]])
```

## Instance methods

### FmrbGfx::Mesh#point_count

<pre class="fmrb-sig"><code>point_count() -&gt; <a href="../Integer/">Integer</a></code></pre>

How many points

```ruby
sq.point_count  #=> 3
```

### FmrbGfx::Mesh#line_count

<pre class="fmrb-sig"><code>line_count() -&gt; <a href="../Integer/">Integer</a></code></pre>

How many lines

```ruby
sq.line_count  #=> 3
```

### FmrbGfx::Mesh#face_count

<pre class="fmrb-sig"><code>face_count() -&gt; <a href="../Integer/">Integer</a></code></pre>

How many faces (faces:, 0 without)

```ruby
sq.face_count  #=> 1
```

---

*Generated from the API signatures (`sig/`) of fmruby-core develop@90c2bb8f.*
