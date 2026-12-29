# TileRing

Redraws only what is in view

How to use it: [Tile Maps](../tilemap.md).

A mechanism for moving a wide map lightly.

## Class methods

### TileRing.new

<pre class="fmrb-sig"><code>new(
  <a href="../TileMap/">TileMap</a> map,
  <a href="../TileSheet/">TileSheet</a> sheet,
  tiles_w: <a href="../Integer/">Integer</a>,
  tiles_h: <a href="../Integer/">Integer</a>,
  ?clear_color: <a href="../Integer/">Integer</a>?
) -&gt; TileRing</code></pre>

Make the ring buffer that scrolls

Uses a canvas a little larger than the view as a ring, stamping only the
columns that have just come into sight. It is shown with
`FmrbGfx#set_viewport`, so **use it only where that works** (where, and
how to tell, is in set_viewport's help).
**`tiles_w:` and `tiles_h:` are required** (the size of the ring canvas in tiles, at least the visible tiles + 1).
Each square is filled with `clear_color:` (RGB332, 0 when left out --
what a new canvas holds) before it is stamped, so see-through pixels and
squares outside the map do not keep the old picture. nil does not fill
(one command less per square).
```ruby
ring = TileRing.new(map, sheet,
  tiles_w: 12, tiles_h: 12)
```

## Instance methods

### TileRing#buf_w

<pre class="fmrb-sig"><code>buf_w() -&gt; <a href="../Integer/">Integer</a></code></pre>

The buffer's width in pixels

```ruby
w = ring.buf_w
```

### TileRing#buf_h

<pre class="fmrb-sig"><code>buf_h() -&gt; <a href="../Integer/">Integer</a></code></pre>

The buffer's height in pixels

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

Stamp the columns that came into sight

**Call it every frame after moving.** It stamps only the columns that
have just come into sight, so a small step stamps nothing. true when it
drew something, and then the ring's canvas must be presented or nothing
reaches the screen.
```ruby
ring.ensure_view(@cam_x, @cam_y,
                 320, 240)
```

### TileRing#invalidate

<pre class="fmrb-sig"><code>invalidate(<a href="../Integer/">Integer</a> x, <a href="../Integer/">Integer</a> y) -&gt; void</code></pre>

Stamp that square again next time

The coordinates are map **tiles**. Call it after `TileMap#set_tile`. The
next `ensure_view` stamps the square again if it is in view and returns
true (present then). A square not in the ring is left alone.
```ruby
map.set_tile(x, y, DOOR_OPEN)
ring.invalidate(x, y)
```

### TileRing#invalidate_all

<pre class="fmrb-sig"><code>invalidate_all() -&gt; void</code></pre>

Stamp every square in view again

For when many squares changed (the water's frame, say). The next
`ensure_view` stamps all that is in view.
```ruby
ring.invalidate_all
```

---

*Generated from the API signatures (`sig/`) of fmruby-core develop@d378a1c5.*
