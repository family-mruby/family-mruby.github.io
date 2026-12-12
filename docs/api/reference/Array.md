# Array

An ordered list of elements

Includes `Enumerable`. Here `a[i], a[j] = a[j], a[i]` does not work (swap
through a temporary). A block call costs about 0.4ms, so in a per-frame
loop write `while` instead. The methods listed are the ones apps use,
such as `push`, `each` and `include?`.

## Class methods

### Array.new

<pre class="fmrb-sig"><code>new(?<a href="../Integer/">Integer</a> size, ?untyped object) -&gt; Array</code></pre>

Make an array

Reserving the size up front beats growing it item by item. The second
argument fills it.
```ruby
a = Array.new
b = Array.new(16, 0)
```

## Instance methods

### Array#*

<pre class="fmrb-sig"><code>*(<a href="../Integer/">Integer</a> | <a href="../String/">String</a> count_or_separator) -&gt; (Array[untyped] | <a href="../String/">String</a>)</code></pre>

Repeat it, or join it with a string

A number repeats the elements; a string does what `join` does.
```ruby
[0] * 3         #=> [0, 0, 0]
[1, 2] * ","    #=> "1,2"
```

### Array#<<

<pre class="fmrb-sig"><code>&lt;&lt;(untyped object) -&gt; self</code></pre>

Append one element

```ruby
a << 1
```

### Array#[]=

<pre class="fmrb-sig"><code>[]=(<a href="../Integer/">Integer</a> index, untyped value) -&gt; untyped
[]=(<a href="../Integer/">Integer</a> start, <a href="../Integer/">Integer</a> length, untyped value) -&gt; untyped</code></pre>

Set element at specified position

**`a[i], a[j] = a[j], a[i]` does not work** here -- a known picoruby gap.
Swap through a temporary instead.
```ruby
a[0] = 1
t = a[i]; a[i] = a[j]; a[j] = t
```

### Array#[]

<pre class="fmrb-sig"><code>[](<a href="../Integer/">Integer</a> index) -&gt; untyped</code></pre>

Get element at specified position

**A negative index counts from the end.** Out of range gives nil, not an
error.
```ruby
a[0]
a[-1]
```

### Array#&

<pre class="fmrb-sig"><code>&amp;(Array other) -&gt; self</code></pre>

Elements that are in both arrays

Keeps what is in both.
```ruby
[1, 2, 3] & [2, 3, 4]  #=> [2, 3]
```

### Array#+

<pre class="fmrb-sig"><code>+(Array other) -&gt; Array</code></pre>

Concatenate arrays

It makes a new array; to add on the end use `push`.
```ruby
c = a + b
```

### Array#-

<pre class="fmrb-sig"><code>-(Array other) -&gt; self</code></pre>

Return new array excluding specified elements

Drops everything the other one has.
```ruby
[1, 2, 3] - [2]  #=> [1, 3]
```

### Array#append

<pre class="fmrb-sig"><code>append(*untyped objects) -&gt; self</code></pre>

Append elements (same as push)

```ruby
a.append(1, 2)
```

### Array#assoc

<pre class="fmrb-sig"><code>assoc(untyped key) -&gt; (Array[untyped] | nil)</code></pre>

Find the inner array whose first item matches

```ruby
[[1, :a], [2, :b]].assoc(2)
#=> [2, :b]
```

### Array#bsearch

<pre class="fmrb-sig"><code>bsearch() { (untyped element) -&gt; untyped } -&gt; untyped</code></pre>

Binary search a sorted array

**Sorted arrays only.** The first element the block is true for, nil when none.
```ruby
[1, 3, 5].bsearch { |x| x >= 3 }  #=> 3
```

### Array#bsearch_index

<pre class="fmrb-sig"><code>bsearch_index() { (untyped element) -&gt; untyped } -&gt; (<a href="../Integer/">Integer</a> | nil)</code></pre>

Binary search, returning the position

```ruby
i = a.bsearch_index { |x| x >= v }
```

### Array#combination

<pre class="fmrb-sig"><code>combination(<a href="../Integer/">Integer</a> n) { (Array[untyped] combination) -&gt; untyped } -&gt; self</code></pre>

Run the block for each combination of n

Without a block, an `Enumerator`.
```ruby
[1, 2, 3].combination(2) { |c| p c }
```

### Array#compact

<pre class="fmrb-sig"><code>compact() -&gt; Array[untyped]</code></pre>

Return it without the nils

```ruby
[1, nil, 2].compact  #=> [1, 2]
```

### Array#compact!

<pre class="fmrb-sig"><code>compact!() -&gt; (Array[untyped] | nil)</code></pre>

Remove the nils in place

```ruby
a.compact!
```

### Array#concat

<pre class="fmrb-sig"><code>concat(Array[untyped] other) -&gt; self</code></pre>

Append the elements of another array

**One array only** (two or more raise ArgumentError).
```ruby
a.concat([3, 4])
```

### Array#delete

<pre class="fmrb-sig"><code>delete(untyped object) -&gt; untyped</code></pre>

Remove every element equal to a value

Returns the value removed, nil when there was none.
```ruby
a.delete(:x)
```

### Array#difference

<pre class="fmrb-sig"><code>difference(*Array[untyped] others) -&gt; Array[untyped]</code></pre>

Return the elements not in the others

```ruby
[1, 2, 3].difference([2])  #=> [1, 3]
```

### Array#dig

<pre class="fmrb-sig"><code>dig(*untyped keys) -&gt; untyped</code></pre>

Fetch a value through nested arrays and hashes

nil when a step on the way is nil (no exception).
```ruby
data.dig(0, :name)
```

### Array#fetch

<pre class="fmrb-sig"><code>fetch(<a href="../Integer/">Integer</a> index, ?untyped default) -&gt; untyped</code></pre>

Return the element at a position, or a default

Outside the array with no default it raises IndexError.
```ruby
a.fetch(5, 0)
```

### Array#fetch_values

<pre class="fmrb-sig"><code>fetch_values(*<a href="../Integer/">Integer</a> indexes) -&gt; Array[untyped]</code></pre>

Return the elements at several positions

```ruby
a.fetch_values(0, 2)
```

### Array#fill

<pre class="fmrb-sig"><code>fill(untyped value, ?<a href="../Integer/">Integer</a> start, ?<a href="../Integer/">Integer</a> length) -&gt; self</code></pre>

Fill elements with a value

```ruby
Array.new(4).fill(0)  #=> [0, 0, 0, 0]
```

### Array#filter!

<pre class="fmrb-sig"><code>filter!() { (untyped element) -&gt; untyped } -&gt; (Array[untyped] | nil)</code></pre>

Keep the elements the block accepts

```ruby
a.filter! { |x| x > 0 }
```

### Array#find

<pre class="fmrb-sig"><code>find() { (untyped element) -&gt; untyped } -&gt; untyped</code></pre>

Return the first element the block accepts

```ruby
a.find { |e| e.id == id }
```

### Array#flatten

<pre class="fmrb-sig"><code>flatten(?<a href="../Integer/">Integer</a> depth) -&gt; Array[untyped]</code></pre>

Return it with nested arrays flattened

```ruby
[1, [2, [3]]].flatten  #=> [1, 2, 3]
```

### Array#flatten!

<pre class="fmrb-sig"><code>flatten!(?<a href="../Integer/">Integer</a> depth) -&gt; (Array[untyped] | nil)</code></pre>

Flatten in place

```ruby
a.flatten!
```

### Array#index

<pre class="fmrb-sig"><code>index(?untyped object) ?{ (untyped element) -&gt; untyped } -&gt; (<a href="../Integer/">Integer</a> | nil)</code></pre>

Return the first position of a value

Search by a value or by a block; nil when not found.
```ruby
[3, 4, 5].index(5)              #=> 2
[3, 4, 5].index { |x| x > 3 }  #=> 1
```

### Array#insert

<pre class="fmrb-sig"><code>insert(<a href="../Integer/">Integer</a> index, *untyped objects) -&gt; self</code></pre>

Insert elements at a position

```ruby
[1, 3].insert(1, 2)  #=> [1, 2, 3]
```

### Array#intersect?

<pre class="fmrb-sig"><code>intersect?(Array[untyped] other) -&gt; bool</code></pre>

Whether it shares an element with another

```ruby
[1, 2].intersect?([2, 3])  #=> true
```

### Array#intersection

<pre class="fmrb-sig"><code>intersection(*Array[untyped] others) -&gt; Array[untyped]</code></pre>

Return the elements in all of them

```ruby
[1, 2].intersection([2, 3])  #=> [2]
```

### Array#keep_if

<pre class="fmrb-sig"><code>keep_if() { (untyped element) -&gt; untyped } -&gt; self</code></pre>

Keep only the elements the block accepts

```ruby
a.keep_if { |x| x.alive? }
```

### Array#map!

<pre class="fmrb-sig"><code>map!() { (untyped element) -&gt; untyped } -&gt; self</code></pre>

Replace each element with the block's result

```ruby
a.map! { |v| v * 2 }
```

### Array#pack

<pre class="fmrb-sig"><code>pack(<a href="../String/">String</a> template) -&gt; <a href="../String/">String</a></code></pre>

Encode the values into bytes by a template

C (a byte), n/N (big-endian 16/32 bits), v/V (little-endian), a/A (strings) and more. `String#unpack` reverses it.
```ruby
[65, 66].pack("C*")  #=> "AB"
[w, h].pack("nn")
```

### Array#permutation

<pre class="fmrb-sig"><code>permutation(?<a href="../Integer/">Integer</a> n) { (Array[untyped] permutation) -&gt; untyped } -&gt; self</code></pre>

Run the block for each permutation

Without a block, an `Enumerator`.
```ruby
[1, 2].permutation { |q| p q }
```

### Array#prepend

<pre class="fmrb-sig"><code>prepend(*untyped objects) -&gt; self</code></pre>

Prepend elements (same as unshift)

```ruby
a.prepend(0)
```

### Array#product

<pre class="fmrb-sig"><code>product(*Array[untyped] others) -&gt; Array[untyped]</code></pre>

Return every pairing with the other arrays

```ruby
[1, 2].product([3])
#=> [[1, 3], [2, 3]]
```

### Array#push

<pre class="fmrb-sig"><code>push(untyped object) -&gt; Array</code></pre>

Append element to end

The same as `<<`; it returns the array so calls can be chained.
```ruby
a.push(1)
a << 1
```

### Array#all?

<pre class="fmrb-sig"><code>all?(*untyped patterns) -&gt; bool
all?(*untyped patterns) { (untyped element) -&gt; untyped } -&gt; bool</code></pre>

Whether every element passes

```ruby
ok = a.all? { |v| v > 0 }
```

### Array#at

<pre class="fmrb-sig"><code>at(<a href="../Integer/">Integer</a> index) -&gt; untyped</code></pre>

Get element at specified position

The same as `[]`.
```ruby
a.at(2)
```

### Array#clear

<pre class="fmrb-sig"><code>clear() -&gt; Array</code></pre>

Remove all elements from array

Empties the array itself, so everyone holding it sees it empty.
```ruby
a.clear
```

### Array#collect!

<pre class="fmrb-sig"><code>collect!() { (untyped element) -&gt; untyped } -&gt; Array[untyped]</code></pre>

Replace each element with the block's result, in place

Rewrites the array in place instead of making a new one.
```ruby
a.collect! { |v| v * 2 }
```

### Array#count

<pre class="fmrb-sig"><code>count(?untyped object) ?{ (untyped element) -&gt; untyped } -&gt; <a href="../Integer/">Integer</a></code></pre>

Return the number of elements

Without an argument, the same as `length`. With a value, the elements
== to it; with a block, the elements it is true for.
```ruby
n = a.count
twos = a.count(2)
big = a.count { |v| v > 10 }
```

### Array#delete_at

<pre class="fmrb-sig"><code>delete_at(<a href="../Integer/">Integer</a> index) -&gt; untyped</code></pre>

Delete element at specified position

The rest shifts down, so deleting while looping forwards skips items --
go backwards.
```ruby
v = a.delete_at(0)
```

### Array#delete_if

<pre class="fmrb-sig"><code>delete_if() { (untyped element) -&gt; untyped } -&gt; self</code></pre>

Delete elements for which block returns true

```ruby
a.delete_if { |v| v.nil? }
```

### Array#each

<pre class="fmrb-sig"><code>each() { (untyped element) -&gt; untyped } -&gt; self</code></pre>

Execute block for each element

**A block call costs about 0.4ms.** In a per-frame loop, `while` with an
index is faster.
```ruby
a.each do |v|
  draw(v)
end
```

### Array#each_index

<pre class="fmrb-sig"><code>each_index() { (<a href="../Integer/">Integer</a> index) -&gt; untyped } -&gt; self</code></pre>

Execute block for each index

```ruby
a.each_index { |i| p i }
```

### Array#empty?

<pre class="fmrb-sig"><code>empty?() -&gt; bool</code></pre>

Check if array is empty

```ruby
return if a.empty?
```

### Array#first

<pre class="fmrb-sig"><code>first() -&gt; untyped</code></pre>

Get first element

nil when empty.
```ruby
v = a.first
```

### Array#include?

<pre class="fmrb-sig"><code>include?(untyped object) -&gt; bool</code></pre>

Check if element is included

It walks from the front, so it is slow on a long array; use a Hash when
you ask often.
```ruby
if a.include?(v)
```

### Array#inspect

<pre class="fmrb-sig"><code>inspect() -&gt; <a href="../String/">String</a></code></pre>

Return string representation for debugging

```ruby
p a
```

### Array#join

<pre class="fmrb-sig"><code>join(?<a href="../String/">String</a> separator) -&gt; <a href="../String/">String</a></code></pre>

Join elements and return string

```ruby
a.join(", ")
```

### Array#last

<pre class="fmrb-sig"><code>last() -&gt; untyped</code></pre>

Get last element

nil when empty.
```ruby
v = a.last
```

### Array#length

<pre class="fmrb-sig"><code>length() -&gt; <a href="../Integer/">Integer</a></code></pre>

Return number of elements in array

```ruby
n = a.length
```

### Array#max

<pre class="fmrb-sig"><code>max() -&gt; untyped
max() { (untyped left, untyped right) -&gt; untyped } -&gt; untyped</code></pre>

The largest element

nil when empty.
```ruby
v = a.max
```

### Array#min

<pre class="fmrb-sig"><code>min() -&gt; untyped
min() { (untyped left, untyped right) -&gt; untyped } -&gt; untyped</code></pre>

The smallest element

nil when empty.
```ruby
v = a.min
```

### Array#pop

<pre class="fmrb-sig"><code>pop(?<a href="../Integer/">Integer</a> count) -&gt; (untyped | self)</code></pre>

Remove and return last element

Takes from the **end**; with a count it returns that many as an array.
```ruby
v = a.pop
vs = a.pop(2)
```

### Array#rassoc

<pre class="fmrb-sig"><code>rassoc(untyped value) -&gt; (Array[untyped] | nil)</code></pre>

Find the inner array whose second item matches

```ruby
pairs.rassoc(:b)
```

### Array#reject

<pre class="fmrb-sig"><code>reject() { (untyped element) -&gt; untyped } -&gt; self</code></pre>

Return array without elements the block matches

Drops the ones the block calls true; invert the test to say what to keep.
```ruby
a.reject { |v| v < 0 }
```

### Array#reject!

<pre class="fmrb-sig"><code>reject!() { (untyped element) -&gt; untyped } -&gt; self</code></pre>

Delete the elements the block matches, in place

Rewrites the array in place.
```ruby
a.reject! { |v| v.nil? }
```

### Array#repeated_combination

<pre class="fmrb-sig"><code>repeated_combination(<a href="../Integer/">Integer</a> n) { (Array[untyped] combination) -&gt; untyped } -&gt; self</code></pre>

Run the block per combination with repeats

```ruby
[1, 2].repeated_combination(2) do |c|
  p c
end
```

### Array#repeated_permutation

<pre class="fmrb-sig"><code>repeated_permutation(<a href="../Integer/">Integer</a> n) { (Array[untyped] permutation) -&gt; untyped } -&gt; self</code></pre>

Run the block per permutation with repeats

```ruby
[0, 1].repeated_permutation(3) do |b|
  p b
end
```

### Array#replace

<pre class="fmrb-sig"><code>replace(Array[untyped] other) -&gt; self</code></pre>

Replace the contents with another array

```ruby
a.replace([1, 2])
```

### Array#reverse

<pre class="fmrb-sig"><code>reverse() -&gt; Array[untyped]</code></pre>

Return the elements in reverse order

```ruby
[1, 2, 3].reverse  #=> [3, 2, 1]
```

### Array#reverse!

<pre class="fmrb-sig"><code>reverse!() -&gt; self</code></pre>

Reverse in place

```ruby
a.reverse!
```

### Array#reverse_each

<pre class="fmrb-sig"><code>reverse_each() { (untyped element) -&gt; untyped } -&gt; self</code></pre>

Run the block from the last element back

Without a block, an `Enumerator`.
```ruby
a.reverse_each { |v| p v }
```

### Array#rfind

<pre class="fmrb-sig"><code>rfind() { (untyped element) -&gt; untyped } -&gt; untyped</code></pre>

Return the last element the block accepts

```ruby
[1, 2, 3].rfind { |x| x < 3 }  #=> 2
```

### Array#rindex

<pre class="fmrb-sig"><code>rindex(?untyped object) ?{ (untyped element) -&gt; untyped } -&gt; (<a href="../Integer/">Integer</a> | nil)</code></pre>

Return the last position of a value

```ruby
[1, 2, 1].rindex(1)  #=> 2
```

### Array#rotate

<pre class="fmrb-sig"><code>rotate(?<a href="../Integer/">Integer</a> count) -&gt; Array[untyped]</code></pre>

Return it rotated

```ruby
[1, 2, 3].rotate  #=> [2, 3, 1]
```

### Array#rotate!

<pre class="fmrb-sig"><code>rotate!(?<a href="../Integer/">Integer</a> count) -&gt; self</code></pre>

Rotate in place

```ruby
queue.rotate!
```

### Array#select

<pre class="fmrb-sig"><code>select() { (untyped element) -&gt; untyped } -&gt; Array[untyped]</code></pre>

Return the elements the block accepts

Returns a **new array** of the elements for which the block is true (the original is
not changed). Without a block, an `Enumerator`.
```ruby
ids = ids.select { |i| ok?(i) }
```

### Array#select!

<pre class="fmrb-sig"><code>select!() { (untyped element) -&gt; untyped } -&gt; (Array[untyped] | nil)</code></pre>

Keep the elements the block accepts

nil when nothing was removed.
```ruby
a.select! { |x| x > 0 }
```

### Array#shift

<pre class="fmrb-sig"><code>shift(?<a href="../Integer/">Integer</a> count) -&gt; (untyped | self)</code></pre>

Remove and return first element

Takes from the **front** -- a queue.
```ruby
v = a.shift
```

### Array#size

<pre class="fmrb-sig"><code>size() -&gt; <a href="../Integer/">Integer</a></code></pre>

Return the number of elements

```ruby
a.size
```

### Array#slice!

<pre class="fmrb-sig"><code>slice!(untyped index_or_range, ?<a href="../Integer/">Integer</a> length) -&gt; untyped</code></pre>

Cut elements out and remove them

```ruby
a.slice!(0, 2)
```

### Array#shuffle

<pre class="fmrb-sig"><code>shuffle(?random: <a href="../Random/">Random</a>) -&gt; Array[untyped]</code></pre>

Return a shuffled copy

A new array with the elements in a random order. Pass a `Random` as `random:`
to shuffle with its sequence (a fixed seed gives the same order); without it the
default sequence `rand` uses.
```ruby
deck = cards.shuffle
```

### Array#shuffle!

<pre class="fmrb-sig"><code>shuffle!(?random: <a href="../Random/">Random</a>) -&gt; self</code></pre>

Shuffle in place

Shuffles like `shuffle`, in place.
```ruby
deck.shuffle!
```

### Array#sample

<pre class="fmrb-sig"><code>sample(?<a href="../Integer/">Integer</a> n, ?random: <a href="../Random/">Random</a>) -&gt; untyped</code></pre>

Pick elements at random

Without n, one element (nil when empty). With n, an array of n elements from
different positions (at most the size). `random:` as for `shuffle`.
```ruby
c = colors.sample
two = colors.sample(2)
```

### Array#sort

<pre class="fmrb-sig"><code>sort() -&gt; self
sort() { (untyped left, untyped right) -&gt; untyped } -&gt; self</code></pre>

Return sorted array

It raises when the values cannot be compared -- numbers mixed with
strings.
```ruby
b = a.sort
```

### Array#sort!

<pre class="fmrb-sig"><code>sort!() -&gt; self
sort!() { (untyped left, untyped right) -&gt; untyped } -&gt; self</code></pre>

Sort destructively

Sorts in place.
```ruby
a.sort!
```

### Array#slice

<pre class="fmrb-sig"><code>slice(untyped index_or_range) -&gt; untyped</code></pre>

Get subarray

```ruby
a.slice(1, 2)
```

### Array#to_h

<pre class="fmrb-sig"><code>to_h() -&gt; <a href="../Hash/">Hash</a>[untyped, untyped]</code></pre>

Make a hash from [key, value] pairs

```ruby
[[:a, 1]].to_h  #=> {a: 1}
```

### Array#transpose

<pre class="fmrb-sig"><code>transpose() -&gt; Array[untyped]</code></pre>

Swap rows and columns

```ruby
[[1, 2], [3, 4]].transpose
#=> [[1, 3], [2, 4]]
```

### Array#union

<pre class="fmrb-sig"><code>union(*Array[untyped] others) -&gt; Array[untyped]</code></pre>

Return the elements of all, without repeats

```ruby
[1, 2].union([2, 3])  #=> [1, 2, 3]
```

### Array#uniq

<pre class="fmrb-sig"><code>uniq() -&gt; self</code></pre>

Return array with duplicates removed

Keeps the first of each; the order of first appearance is kept.
```ruby
b = a.uniq
```

### Array#uniq!

<pre class="fmrb-sig"><code>uniq!() -&gt; self</code></pre>

Remove duplicates destructively

**nil when nothing changed.**
```ruby
a.uniq!
```

### Array#unshift

<pre class="fmrb-sig"><code>unshift(untyped object) -&gt; Array</code></pre>

Prepend element to beginning

Puts it at the front, which shifts everything else along.
```ruby
a.unshift(0)
```

### Array#values_at

<pre class="fmrb-sig"><code>values_at(*<a href="../Integer/">Integer</a> indexes) -&gt; Array[untyped]</code></pre>

Return the elements at several positions

```ruby
[1, 2, 3].values_at(0, 2)  #=> [1, 3]
```

### Array#|

<pre class="fmrb-sig"><code>|(Array other) -&gt; Array</code></pre>

The two arrays joined, without duplicates

Joins the two and drops the duplicates.
```ruby
[1, 2] | [2, 3]  #=> [1, 2, 3]
```

---

*Generated from the API signatures (`sig/`) of fmruby-core develop@8c8dcc7b.*
