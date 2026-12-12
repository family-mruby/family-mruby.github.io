# Enumerator

An iteration held as a value

Returned by a method that takes a block when called without one
(`each_slice(2)`, `each`, `map`). Chain `with_index`, or take items one by one
with `next` (which runs on a Fiber).
```ruby
list.each.with_index(1) do |v, i|
  puts "#{i}: #{v}"
end
e = [10, 20].each
e.next  #=> 10
```

## Class methods

### Enumerator.new

<pre class="fmrb-sig"><code>new() { (untyped yielder) -&gt; untyped } -&gt; Enumerator</code></pre>

An Enumerator whose block makes the items

The block hands items to its y with `y << value`.
```ruby
fib = Enumerator.new do |y|
  a, b = 0, 1
  loop { y << a; a, b = b, a + b }
end
fib.take(5)  #=> [0, 1, 1, 2, 3]
```

## Instance methods

### Enumerator#with_index

<pre class="fmrb-sig"><code>with_index(?<a href="../Integer/">Integer</a> offset) ?{ (untyped item, <a href="../Integer/">Integer</a> index) -&gt; untyped } -&gt; untyped</code></pre>

Iterate with a running number

The number starts at offset (0 when left out).
```ruby
names.map.with_index(1) { |n, i| "#{i}.#{n}" }
```

### Enumerator#with_object

<pre class="fmrb-sig"><code>with_object(untyped object) { (untyped item, untyped object) -&gt; untyped } -&gt; untyped</code></pre>

Iterate carrying one object

```ruby
list.each.with_object([]) { |v, a| a << v }
```

### Enumerator#next

<pre class="fmrb-sig"><code>next() -&gt; untyped</code></pre>

Take the next item

**After the end, StopIteration** (inside `loop`, the loop ends).
```ruby
e = [1, 2].each
loop { p e.next }
```

### Enumerator#peek

<pre class="fmrb-sig"><code>peek() -&gt; untyped</code></pre>

Look at the next item without moving on

```ruby
e.peek
```

### Enumerator#rewind

<pre class="fmrb-sig"><code>rewind() -&gt; self</code></pre>

Go back to the start

```ruby
e.rewind
```

### Enumerator#size

<pre class="fmrb-sig"><code>size() -&gt; (<a href="../Integer/">Integer</a> | nil)</code></pre>

The number of items, or nil if unknown

```ruby
[1, 2].each.size  #=> 2
```

---

*Generated from the API signatures (`sig/`) of fmruby-core develop@8c8dcc7b.*
