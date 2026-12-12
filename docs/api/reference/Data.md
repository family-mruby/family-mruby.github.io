# Data

Build a value class with read-only fields

`Data.define(:x, :y)` returns a new class. The fields cannot be changed;
`with` makes a new value instead. `new` takes positions or keywords.
```ruby
Pt = Data.define(:x, :y)
a = Pt.new(x: 1, y: 2)
b = a.with(y: 3)
a == Pt.new(1, 2)  #=> true
```

## Class methods

### Data.define

<pre class="fmrb-sig"><code>define(*<a href="../Symbol/">Symbol</a> fields) ?{ () -&gt; untyped } -&gt; <a href="../Class/">Class</a></code></pre>

Build a class from field names

```ruby
Pt = Data.define(:x, :y)
```

## Instance methods

### Data#with

<pre class="fmrb-sig"><code>with(**untyped fields) -&gt; self</code></pre>

A new value with some fields changed

```ruby
b = a.with(y: 3)
```

### Data#members

<pre class="fmrb-sig"><code>members() -&gt; <a href="../Array/">Array</a>[<a href="../Symbol/">Symbol</a>]</code></pre>

The field names

```ruby
a.members  #=> [:x, :y]
```

### Data#to_h

<pre class="fmrb-sig"><code>to_h() ?{ (<a href="../Symbol/">Symbol</a> name, untyped value) -&gt; <a href="../Array/">Array</a>[untyped] } -&gt; <a href="../Hash/">Hash</a>[<a href="../Symbol/">Symbol</a>, untyped]</code></pre>

A hash of field names and values

```ruby
a.to_h  #=> {x: 1, y: 2}
```

### Data#==

<pre class="fmrb-sig"><code>==(untyped other) -&gt; bool</code></pre>

Whether every field is ==

```ruby
a == Pt.new(x: 1, y: 2)
```

---

*Generated from the API signatures (`sig/`) of fmruby-core develop@8c8dcc7b.*
