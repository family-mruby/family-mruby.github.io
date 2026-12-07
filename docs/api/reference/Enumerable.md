# Enumerable

Iteration helpers for anything with each

Included by `Array` and `Hash`, and the parent of `Range`. Listed here are `each`,
`each_with_index`, `map` and `to_a`. `map` builds a new array (`collect!`
changes the receiver).

## Instance methods

### Enumerable#all?

<pre class="fmrb-sig"><code>all?() { (untyped item) -&gt; untyped } -&gt; bool</code></pre>

Whether the block is true for every item

```ruby
ok = list.all? { |v| v > 0 }
```

### Enumerable#any?

<pre class="fmrb-sig"><code>any?() { (untyped item) -&gt; untyped } -&gt; bool</code></pre>

Whether the block is true for any item

```ruby
hit = list.any? { |v| v.zero? }
```

### Enumerable#collect

<pre class="fmrb-sig"><code>collect() { (untyped item) -&gt; untyped } -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

Collect the block's results (same as map)

```ruby
b = a.collect { |v| v + 1 }
```

### Enumerable#detect

<pre class="fmrb-sig"><code>detect() { (untyped item) -&gt; untyped } -&gt; untyped</code></pre>

The first item the block accepts

```ruby
e = list.detect { |v| v > 3 }
```

### Enumerable#each

<pre class="fmrb-sig"><code>each() { (untyped item) -&gt; untyped } -&gt; untyped</code></pre>

Run the block for each item

```ruby
obj.each { |v| p v }
```

### Enumerable#each_with_index

<pre class="fmrb-sig"><code>each_with_index() { (untyped item, <a href="../Integer/">Integer</a> index) -&gt; untyped } -&gt; untyped</code></pre>

Run the block with the item and its position

**The block takes two**: the value and its position.
```ruby
a.each_with_index do |v, i|
  draw(i, v)
end
```

### Enumerable#entries

<pre class="fmrb-sig"><code>entries() -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

Turn it into an array (same as to_a)

```ruby
(1..3).entries  #=> [1, 2, 3]
```

### Enumerable#find

<pre class="fmrb-sig"><code>find() { (untyped item) -&gt; untyped } -&gt; untyped</code></pre>

Return the first item the block accepts

nil when none.
```ruby
e = list.find { |v| v > 3 }
```

### Enumerable#find_all

<pre class="fmrb-sig"><code>find_all() { (untyped item) -&gt; untyped } -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

The items the block accepts

```ruby
big = list.find_all { |v| v > 3 }
```

### Enumerable#grep

<pre class="fmrb-sig"><code>grep(untyped pattern) -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

Return the items that match with ===

Select by a class or a range (there is no Regexp).
```ruby
[1, "a", 2].grep(Integer)  #=> [1, 2]
```

### Enumerable#include?

<pre class="fmrb-sig"><code>include?(untyped object) -&gt; bool</code></pre>

Whether it contains a value

```ruby
(1..9).include?(5)
```

### Enumerable#inject

<pre class="fmrb-sig"><code>inject(?untyped initial) ?{ (untyped memo, untyped item) -&gt; untyped } -&gt; untyped</code></pre>

Fold the items into one value

For a total use `inject(:+)` (there is no `sum`).
```ruby
[1, 2, 3].inject(:+)            #=> 6
a.inject(0) { |s, v| s + v }
```

### Enumerable#map

<pre class="fmrb-sig"><code>map() { (untyped item) -&gt; untyped } -&gt; <a href="../Array/">Array</a></code></pre>

Return an array of what the block gave back

It makes a new array; `collect!` rewrites in place.
```ruby
b = a.map { |v| v * 2 }
```

### Enumerable#max

<pre class="fmrb-sig"><code>max() ?{ (untyped a, untyped b) -&gt; <a href="../Integer/">Integer</a> } -&gt; untyped</code></pre>

Return the largest item

It takes no count (`max(2)` is refused).
```ruby
list.max
```

### Enumerable#member?

<pre class="fmrb-sig"><code>member?(untyped object) -&gt; bool</code></pre>

Whether it contains a value

```ruby
(1..9).member?(5)
```

### Enumerable#min

<pre class="fmrb-sig"><code>min() ?{ (untyped a, untyped b) -&gt; <a href="../Integer/">Integer</a> } -&gt; untyped</code></pre>

Return the smallest item

```ruby
list.min
```

### Enumerable#partition

<pre class="fmrb-sig"><code>partition() { (untyped item) -&gt; untyped } -&gt; <a href="../Array/">Array</a>[<a href="../Array/">Array</a>[untyped]]</code></pre>

Split into the accepted and the rest

```ruby
yes, no = a.partition { |v| v > 1 }
```

### Enumerable#reduce

<pre class="fmrb-sig"><code>reduce(?untyped initial) ?{ (untyped memo, untyped item) -&gt; untyped } -&gt; untyped</code></pre>

Fold the items (same as inject)

```ruby
a.reduce(:+)
```

### Enumerable#reject

<pre class="fmrb-sig"><code>reject() { (untyped item) -&gt; untyped } -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

Return the items the block rejects

```ruby
odd = (1..9).reject { |v| v % 2 == 0 }
```

### Enumerable#select

<pre class="fmrb-sig"><code>select() { (untyped item) -&gt; untyped } -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

Return the items the block accepts

```ruby
big = (1..9).select { |v| v > 5 }
```

### Enumerable#sort

<pre class="fmrb-sig"><code>sort() ?{ (untyped a, untyped b) -&gt; <a href="../Integer/">Integer</a> } -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

Return the items sorted

There is no `sort_by`; return `<=>` from the block.
```ruby
list.sort
h.sort { |a, b| a[1] <=> b[1] }
```

### Enumerable#to_a

<pre class="fmrb-sig"><code>to_a() -&gt; <a href="../Array/">Array</a></code></pre>

Turn it into an array

```ruby
a = obj.to_a
```

---

*Generated from the API signatures (`sig/`) of fmruby-core develop@5d436252.*
