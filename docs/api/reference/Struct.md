# Struct

Build a class with named fields

`Struct.new(:x, :y)` returns a new class. The fields can be read and written
(`Data` for read-only ones). A block adds methods.
```ruby
Point = Struct.new(:x, :y)
pt = Point.new(1, 2)
pt.x += 1
pt.to_a  #=> [2, 2]
```

## Class methods

### Struct.new

<pre class="fmrb-sig"><code>new(*<a href="../Symbol/">Symbol</a> fields, ?keyword_init: bool) ?{ () -&gt; untyped } -&gt; <a href="../Class/">Class</a></code></pre>

Build a class from field names

`keyword_init: true` makes it `new(x: 1, y: 2)`.
```ruby
Point = Struct.new(:x, :y)
Cfg = Struct.new(:w, :h,
  keyword_init: true)
```

## Instance methods

### Struct#members

<pre class="fmrb-sig"><code>members() -&gt; <a href="../Array/">Array</a>[<a href="../Symbol/">Symbol</a>]</code></pre>

The field names

```ruby
pt.members  #=> [:x, :y]
```

### Struct#to_a

<pre class="fmrb-sig"><code>to_a() -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

The field values as an array

```ruby
x, y = pt.to_a
```

### Struct#values

<pre class="fmrb-sig"><code>values() -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

The field values (same as to_a)

```ruby
pt.values
```

### Struct#to_h

<pre class="fmrb-sig"><code>to_h() ?{ (<a href="../Symbol/">Symbol</a> name, untyped value) -&gt; <a href="../Array/">Array</a>[untyped] } -&gt; <a href="../Hash/">Hash</a>[<a href="../Symbol/">Symbol</a>, untyped]</code></pre>

A hash of field names and values

```ruby
pt.to_h  #=> {x: 1, y: 2}
```

### Struct#[]

<pre class="fmrb-sig"><code>[](<a href="../Symbol/">Symbol</a> | <a href="../String/">String</a> | <a href="../Integer/">Integer</a> field) -&gt; untyped</code></pre>

Read a field by name or position

```ruby
pt[:x]
pt[0]
```

### Struct#[]=

<pre class="fmrb-sig"><code>[]=(<a href="../Symbol/">Symbol</a> | <a href="../String/">String</a> | <a href="../Integer/">Integer</a> field, untyped value) -&gt; untyped</code></pre>

Write a field by name or position

```ruby
pt[:x] = 5
```

### Struct#each

<pre class="fmrb-sig"><code>each() { (untyped value) -&gt; untyped } -&gt; self</code></pre>

Yield each field value

```ruby
pt.each { |v| p v }
```

### Struct#size

<pre class="fmrb-sig"><code>size() -&gt; <a href="../Integer/">Integer</a></code></pre>

The number of fields

```ruby
pt.size  #=> 2
```

### Struct#==

<pre class="fmrb-sig"><code>==(untyped other) -&gt; bool</code></pre>

Whether every field is ==

```ruby
Point.new(1, 2) == Point.new(1, 2)
```

---

*Generated from the API signatures (`sig/`) of fmruby-core develop@8c8dcc7b.*
