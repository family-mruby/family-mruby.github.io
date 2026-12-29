# Enumerable

Iteration helpers for anything with each

Included by `Array` and `Hash`, and the parent of `Range`. `map` builds a new
array (`collect!` changes the receiver). Most methods that take a block return
an `Enumerator` without one (`each_slice(2).to_a`, `each.with_index(1)`).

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

Select by a class, a range or a `Regexp`.
```ruby
[1, "a", 2].grep(Integer)  #=> [1, 2]
["a.rb", "b.txt"].grep(/\.rb\z/)
#=> ["a.rb"]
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

For a plain total, `sum` is shorter.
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

The block returns `<=>`. To sort by one value, `sort_by` is shorter.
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

### Enumerable#sort_by

<pre class="fmrb-sig"><code>sort_by() { (untyped item) -&gt; untyped } -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

Return the items sorted by the block's value

```ruby
list.sort_by { |e| e.score }
```

### Enumerable#sum

<pre class="fmrb-sig"><code>sum(?untyped init) ?{ (untyped item) -&gt; untyped } -&gt; untyped</code></pre>

Return the total

Empty gives init (0 when left out). With a block, the block's values are added.
```ruby
[1, 2, 3].sum                 #=> 6
items.sum { |e| e.price }
```

### Enumerable#group_by

<pre class="fmrb-sig"><code>group_by() { (untyped item) -&gt; untyped } -&gt; <a href="../Hash/">Hash</a>[untyped, <a href="../Array/">Array</a>[untyped]]</code></pre>

Group the items by the block's value

```ruby
[1, 2, 3].group_by { |v| v % 2 }
#=> {1=>[1, 3], 0=>[2]}
```

### Enumerable#each_slice

<pre class="fmrb-sig"><code>each_slice(<a href="../Integer/">Integer</a> n) ?{ (<a href="../Array/">Array</a>[untyped] slice) -&gt; untyped } -&gt; (nil | <a href="../Enumerator/">Enumerator</a>)</code></pre>

Yield the items n at a time

The last slice may be shorter than n. Without a block, an `Enumerator`.
```ruby
[1, 2, 3].each_slice(2) { |s| p s }
rows = list.each_slice(4).to_a
```

### Enumerable#each_cons

<pre class="fmrb-sig"><code>each_cons(<a href="../Integer/">Integer</a> n) ?{ (<a href="../Array/">Array</a>[untyped] run) -&gt; untyped } -&gt; (nil | <a href="../Enumerator/">Enumerator</a>)</code></pre>

Yield each run of n consecutive items

```ruby
[1, 2, 3].each_cons(2) { |a, b| p b - a }
```

### Enumerable#tally

<pre class="fmrb-sig"><code>tally() -&gt; <a href="../Hash/">Hash</a>[untyped, <a href="../Integer/">Integer</a>]</code></pre>

Count each distinct item

```ruby
%w[a b a].tally  #=> {"a"=>2, "b"=>1}
```

### Enumerable#min_by

<pre class="fmrb-sig"><code>min_by() { (untyped item) -&gt; untyped } -&gt; untyped</code></pre>

The item with the smallest block value

```ruby
near = enemies.min_by { |e| e.dist }
```

### Enumerable#max_by

<pre class="fmrb-sig"><code>max_by() { (untyped item) -&gt; untyped } -&gt; untyped</code></pre>

The item with the largest block value

```ruby
best = scores.max_by { |s| s.points }
```

### Enumerable#minmax

<pre class="fmrb-sig"><code>minmax() ?{ (untyped a, untyped b) -&gt; <a href="../Integer/">Integer</a> } -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

Return [min, max]

```ruby
lo, hi = [3, 1, 2].minmax
```

### Enumerable#each_with_object

<pre class="fmrb-sig"><code>each_with_object(untyped object) { (untyped item, untyped object) -&gt; untyped } -&gt; untyped</code></pre>

Carry one object through and return it

```ruby
[1, 2].each_with_object([]) do |v, a|
  a << v * 2
end
```

### Enumerable#flat_map

<pre class="fmrb-sig"><code>flat_map() { (untyped item) -&gt; untyped } -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

Map, then flatten one level

```ruby
[[1], [2, 3]].flat_map { |a| a }
```

### Enumerable#filter_map

<pre class="fmrb-sig"><code>filter_map() { (untyped item) -&gt; untyped } -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

Map, dropping nil and false results

```ruby
ids = items.filter_map { |e| e.id if e.ok }
```

### Enumerable#first

<pre class="fmrb-sig"><code>first(?<a href="../Integer/">Integer</a> n) -&gt; untyped</code></pre>

The first item, or the first n

```ruby
(1..9).first(3)  #=> [1, 2, 3]
```

### Enumerable#take

<pre class="fmrb-sig"><code>take(<a href="../Integer/">Integer</a> n) -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

The first n items as an array

```ruby
top = list.take(3)
```

### Enumerable#drop

<pre class="fmrb-sig"><code>drop(<a href="../Integer/">Integer</a> n) -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

All but the first n items

```ruby
rest = list.drop(1)
```

### Enumerable#take_while

<pre class="fmrb-sig"><code>take_while() { (untyped item) -&gt; untyped } -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

The leading items while the block is true

```ruby
[1, 2, 5, 1].take_while { |v| v < 3 }
```

### Enumerable#drop_while

<pre class="fmrb-sig"><code>drop_while() { (untyped item) -&gt; untyped } -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

The rest after the block turns false

```ruby
[1, 2, 5, 1].drop_while { |v| v < 3 }
```

### Enumerable#zip

<pre class="fmrb-sig"><code>zip(*untyped others) -&gt; <a href="../Array/">Array</a>[<a href="../Array/">Array</a>[untyped]]</code></pre>

Pair up items at the same position

```ruby
[1, 2].zip([:a, :b])  #=> [[1, :a], [2, :b]]
```

### Enumerable#find_index

<pre class="fmrb-sig"><code>find_index(?untyped value) ?{ (untyped item) -&gt; untyped } -&gt; (<a href="../Integer/">Integer</a> | nil)</code></pre>

The position of the first match

```ruby
i = list.find_index { |e| e.done }
```

### Enumerable#none?

<pre class="fmrb-sig"><code>none?(?untyped pattern) ?{ (untyped item) -&gt; untyped } -&gt; bool</code></pre>

Whether the block is true for none

```ruby
ok = list.none? { |v| v < 0 }
```

### Enumerable#one?

<pre class="fmrb-sig"><code>one?(?untyped pattern) ?{ (untyped item) -&gt; untyped } -&gt; bool</code></pre>

Whether the block is true for exactly one

```ruby
list.one? { |v| v.zero? }
```

### Enumerable#count

<pre class="fmrb-sig"><code>count(?untyped value) ?{ (untyped item) -&gt; untyped } -&gt; <a href="../Integer/">Integer</a></code></pre>

Count the items

With an argument, the items == it; with a block, the ones it is true for.
```ruby
n = list.count { |v| v > 0 }
```

### Enumerable#uniq

<pre class="fmrb-sig"><code>uniq() ?{ (untyped item) -&gt; untyped } -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

The items without duplicates

```ruby
names = list.uniq { |e| e.name }
```

### Enumerable#lazy

<pre class="fmrb-sig"><code>lazy() -&gt; <a href="../Enumerator/">Enumerator</a></code></pre>

Return an Enumerator::Lazy

Chained `map`, `select` and so on compute nothing until `first` or the like
takes items out, so it works on endless ranges too.
```ruby
(1..Float::INFINITY).lazy
  .map { |v| v * v }
  .select { |v| v.even? }
  .first(2)  #=> [4, 16]
```

---

*Generated from the API signatures (`sig/`) of fmruby-core develop@90c2bb8f.*
