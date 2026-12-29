# FmrbGfx::Camera3D

The camera a 3D scene is seen from

How to use it: [Drawing](../fmrb_gfx.md).

The camera looks down +z, x to the right and y up; a point (x, y, z), as
the camera sees it, is at `(cx + x * focal / z, cy - y * focal / z)`.
Angles are 1024 a turn, turned roll, then pitch, then yaw. Every value is
an integer (a Float is rounded). Give it to FmrbGfx#draw_mesh,
FmrbGfx#fill_mesh and FmrbGfx#draw_lines3d.

## Class methods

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

Make a camera

Left out, the place and the angles are 0, focal 256, cx and cy 0, near
10 and far 0 (no far plane). Set cx and cy to the middle of the area.

Fog: with fog_far past fog_near, a line's color goes toward fog_color
(make it the background's) in fog_steps steps from depth fog_near to
fog_far (no fog by default, fog_color 0, fog_steps 8). A line's depth is
its middle. The steps are those of RGB332's red, green and blue on every
board. With fog the lines go with a color each, 15 to a command, not 17.
```ruby
@cam = FmrbGfx::Camera3D.new(
  focal: 220, cx: 213, cy: 96,
  near: 12, far: 2000,
  fog_near: 300, fog_far: 1500)
```

## Instance methods

### FmrbGfx::Camera3D#move_to

<pre class="fmrb-sig"><code>move_to(<a href="../Integer/">Integer</a> x, <a href="../Integer/">Integer</a> y, <a href="../Integer/">Integer</a> z) -&gt; FmrbGfx::Camera3D</code></pre>

Move the camera

```ruby
@cam.move_to(0, 40, -100)
```

### FmrbGfx::Camera3D#turn_to

<pre class="fmrb-sig"><code>turn_to(<a href="../Integer/">Integer</a> yaw, <a href="../Integer/">Integer</a> pitch, <a href="../Integer/">Integer</a> roll) -&gt; FmrbGfx::Camera3D</code></pre>

Turn the camera

```ruby
@cam.turn_to(@yaw, 0, 0)
```

### FmrbGfx::Camera3D#project

<pre class="fmrb-sig"><code>project(<a href="../Integer/">Integer</a> x, <a href="../Integer/">Integer</a> y, <a href="../Integer/">Integer</a> z) -&gt; [ <a href="../Integer/">Integer</a>, <a href="../Integer/">Integer</a> ]?</code></pre>

Where a 3D point is on the screen

Returns `[sx, sy]`, or nil before the near plane (behind the camera
too). Draws nothing (hit tests, labels). The same calculation as
draw_mesh.
```ruby
pos = @cam.project(0, 0, 300)
@gfx.draw_text(pos[0], pos[1],
  "A", FmrbGfx::WHITE) if pos
```

### FmrbGfx::Camera3D#depth

<pre class="fmrb-sig"><code>depth(<a href="../Integer/">Integer</a> x, <a href="../Integer/">Integer</a> y, <a href="../Integer/">Integer</a> z) -&gt; <a href="../Integer/">Integer</a></code></pre>

How deep a 3D point is

The distance along the way the camera looks (an integer), negative
behind it. For calling fill_mesh for the farthest shape first. Draws
nothing.
```ruby
@cam.depth(0, 0, 300)  #=> 300
```

### FmrbGfx::Camera3D#x

<pre class="fmrb-sig"><code>x() -&gt; <a href="../Integer/">Integer</a></code></pre>

The camera's x

```ruby
@cam.x
```

### FmrbGfx::Camera3D#x=

<pre class="fmrb-sig"><code>x=(<a href="../Integer/">Integer</a> v) -&gt; <a href="../Integer/">Integer</a></code></pre>

Set x

```ruby
@cam.x = 10
```

### FmrbGfx::Camera3D#y

<pre class="fmrb-sig"><code>y() -&gt; <a href="../Integer/">Integer</a></code></pre>

The camera's y (up is +)

```ruby
@cam.y
```

### FmrbGfx::Camera3D#y=

<pre class="fmrb-sig"><code>y=(<a href="../Integer/">Integer</a> v) -&gt; <a href="../Integer/">Integer</a></code></pre>

Set y

```ruby
@cam.y = 10
```

### FmrbGfx::Camera3D#z

<pre class="fmrb-sig"><code>z() -&gt; <a href="../Integer/">Integer</a></code></pre>

The camera's z (it looks down +z)

```ruby
@cam.z
```

### FmrbGfx::Camera3D#z=

<pre class="fmrb-sig"><code>z=(<a href="../Integer/">Integer</a> v) -&gt; <a href="../Integer/">Integer</a></code></pre>

Set z

```ruby
@cam.z = 10
```

### FmrbGfx::Camera3D#yaw

<pre class="fmrb-sig"><code>yaw() -&gt; <a href="../Integer/">Integer</a></code></pre>

Turn left or right (1024 a turn, + is right)

```ruby
@cam.yaw
```

### FmrbGfx::Camera3D#yaw=

<pre class="fmrb-sig"><code>yaw=(<a href="../Integer/">Integer</a> v) -&gt; <a href="../Integer/">Integer</a></code></pre>

Set yaw

```ruby
@cam.yaw = 10
```

### FmrbGfx::Camera3D#pitch

<pre class="fmrb-sig"><code>pitch() -&gt; <a href="../Integer/">Integer</a></code></pre>

Turn up or down (1024 a turn, + is up)

```ruby
@cam.pitch
```

### FmrbGfx::Camera3D#pitch=

<pre class="fmrb-sig"><code>pitch=(<a href="../Integer/">Integer</a> v) -&gt; <a href="../Integer/">Integer</a></code></pre>

Set pitch

```ruby
@cam.pitch = 10
```

### FmrbGfx::Camera3D#roll

<pre class="fmrb-sig"><code>roll() -&gt; <a href="../Integer/">Integer</a></code></pre>

The tilt (1024 a turn)

+ tilts the camera to the left (the scene turns clockwise on the screen).
```ruby
@cam.roll
```

### FmrbGfx::Camera3D#roll=

<pre class="fmrb-sig"><code>roll=(<a href="../Integer/">Integer</a> v) -&gt; <a href="../Integer/">Integer</a></code></pre>

Set roll

```ruby
@cam.roll = 10
```

### FmrbGfx::Camera3D#focal

<pre class="fmrb-sig"><code>focal() -&gt; <a href="../Integer/">Integer</a></code></pre>

The focal length (larger zooms in)

```ruby
@cam.focal
```

### FmrbGfx::Camera3D#focal=

<pre class="fmrb-sig"><code>focal=(<a href="../Integer/">Integer</a> v) -&gt; <a href="../Integer/">Integer</a></code></pre>

Set focal

```ruby
@cam.focal = 10
```

### FmrbGfx::Camera3D#cx

<pre class="fmrb-sig"><code>cx() -&gt; <a href="../Integer/">Integer</a></code></pre>

The screen center's x

```ruby
@cam.cx
```

### FmrbGfx::Camera3D#cx=

<pre class="fmrb-sig"><code>cx=(<a href="../Integer/">Integer</a> v) -&gt; <a href="../Integer/">Integer</a></code></pre>

Set cx

```ruby
@cam.cx = 10
```

### FmrbGfx::Camera3D#cy

<pre class="fmrb-sig"><code>cy() -&gt; <a href="../Integer/">Integer</a></code></pre>

The screen center's y

```ruby
@cam.cy
```

### FmrbGfx::Camera3D#cy=

<pre class="fmrb-sig"><code>cy=(<a href="../Integer/">Integer</a> v) -&gt; <a href="../Integer/">Integer</a></code></pre>

Set cy

```ruby
@cam.cy = 10
```

### FmrbGfx::Camera3D#near

<pre class="fmrb-sig"><code>near() -&gt; <a href="../Integer/">Integer</a></code></pre>

The near plane's distance (1 or more)

```ruby
@cam.near
```

### FmrbGfx::Camera3D#near=

<pre class="fmrb-sig"><code>near=(<a href="../Integer/">Integer</a> v) -&gt; <a href="../Integer/">Integer</a></code></pre>

Set near

```ruby
@cam.near = 10
```

### FmrbGfx::Camera3D#far

<pre class="fmrb-sig"><code>far() -&gt; <a href="../Integer/">Integer</a></code></pre>

The far plane's distance (0 for none)

```ruby
@cam.far
```

### FmrbGfx::Camera3D#far=

<pre class="fmrb-sig"><code>far=(<a href="../Integer/">Integer</a> v) -&gt; <a href="../Integer/">Integer</a></code></pre>

Set far

```ruby
@cam.far = 10
```

### FmrbGfx::Camera3D#fog_near

<pre class="fmrb-sig"><code>fog_near() -&gt; <a href="../Integer/">Integer</a></code></pre>

The depth the fog starts at

```ruby
@cam.fog_near
```

### FmrbGfx::Camera3D#fog_near=

<pre class="fmrb-sig"><code>fog_near=(<a href="../Integer/">Integer</a> v) -&gt; <a href="../Integer/">Integer</a></code></pre>

Set fog_near

```ruby
@cam.fog_near = 300
```

### FmrbGfx::Camera3D#fog_far

<pre class="fmrb-sig"><code>fog_far() -&gt; <a href="../Integer/">Integer</a></code></pre>

The depth that is all fog (0 for none)

```ruby
@cam.fog_far
```

### FmrbGfx::Camera3D#fog_far=

<pre class="fmrb-sig"><code>fog_far=(<a href="../Integer/">Integer</a> v) -&gt; <a href="../Integer/">Integer</a></code></pre>

Set fog_far

```ruby
@cam.fog_far = 1500
```

### FmrbGfx::Camera3D#fog_color

<pre class="fmrb-sig"><code>fog_color() -&gt; <a href="../Integer/">Integer</a></code></pre>

The fog's color (the background's)

```ruby
@cam.fog_color
```

### FmrbGfx::Camera3D#fog_color=

<pre class="fmrb-sig"><code>fog_color=(<a href="../Integer/">Integer</a> v) -&gt; <a href="../Integer/">Integer</a></code></pre>

Set fog_color

```ruby
@cam.fog_color = FmrbGfx::BLACK
```

### FmrbGfx::Camera3D#fog_steps

<pre class="fmrb-sig"><code>fog_steps() -&gt; <a href="../Integer/">Integer</a></code></pre>

How many steps the fog has (1 to 64)

```ruby
@cam.fog_steps
```

### FmrbGfx::Camera3D#fog_steps=

<pre class="fmrb-sig"><code>fog_steps=(<a href="../Integer/">Integer</a> v) -&gt; <a href="../Integer/">Integer</a></code></pre>

Set fog_steps

```ruby
@cam.fog_steps = 4
```

---

*Generated from the API signatures (`sig/`) of fmruby-core develop@90c2bb8f.*
