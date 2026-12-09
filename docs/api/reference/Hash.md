# Hash

A table that maps keys to values

Includes `Enumerable`. Reading a missing key with `[]` gives nil, not an
exception. For a fallback, use `fetch(key, default)` or `Hash.new(default)`.
A String key and a Symbol key are different.

## Class methods

### Hash.new

<pre class="fmrb-sig"><code>new(?untyped default) ?{ (Hash[untyped, untyped] hash, untyped key) -&gt; untyped } -&gt; Hash</code></pre>

Make an empty hash

With a default, reading a missing key gives it (handy for counting).
With a block, a missing key gives the block's value `{ |h, k| ... }`.
**The default is one object shared by every key**, so pass an Array
or a String through a block instead.
```ruby
count = Hash.new(0)
count[:a] += 1
lists = Hash.new { |h, k| h[k] = [] }
```

## Instance methods

### Hash#==

<pre class="fmrb-sig"><code>==(untyped other) -&gt; bool</code></pre>

Perform equality comparison

```ruby
if h == other
```

### Hash#[]

<pre class="fmrb-sig"><code>[](untyped key) -&gt; untyped</code></pre>

Get value for specified key

**A missing key gives nil**; it does not raise.
```ruby
h[:name]
h["name"]
```

### Hash#[]=

<pre class="fmrb-sig"><code>[]=(untyped key, untyped value) -&gt; self</code></pre>

Set value for specified key

**A String key and a Symbol key are different.** Mixing them loses the
value.
```ruby
h[:name] = "a"
```

### Hash#assoc

<pre class="fmrb-sig"><code>assoc(untyped key) -&gt; (<a href="../Array/">Array</a>[untyped] | nil)</code></pre>

Return [key, value] for a key

```ruby
{a: 1}.assoc(:a)  #=> [:a, 1]
```

### Hash#clear

<pre class="fmrb-sig"><code>clear() -&gt; Hash</code></pre>

Remove all elements from hash

```ruby
h.clear
```

### Hash#default

<pre class="fmrb-sig"><code>default() -&gt; untyped</code></pre>

The value given for a missing key

```ruby
Hash.new(0).default  #=> 0
```

### Hash#default=

<pre class="fmrb-sig"><code>default=(untyped value) -&gt; untyped</code></pre>

Set the value given for a missing key

```ruby
h.default = 0
```

### Hash#default_proc

<pre class="fmrb-sig"><code>default_proc() -&gt; (<a href="../Proc/">Proc</a> | nil)</code></pre>

The block called for a missing key

```ruby
h.default_proc
```

### Hash#default_proc=

<pre class="fmrb-sig"><code>default_proc=(<a href="../Proc/">Proc</a> | nil block) -&gt; (<a href="../Proc/">Proc</a> | nil)</code></pre>

Set the block called for a missing key

```ruby
h.default_proc = proc_obj
```

### Hash#delete

<pre class="fmrb-sig"><code>delete(untyped key) -&gt; (untyped | nil)</code></pre>

Delete specified key

Returns what was there, or nil.
```ruby
v = h.delete(:name)
```

### Hash#each

<pre class="fmrb-sig"><code>each() { (untyped key, untyped value) -&gt; untyped } -&gt; self</code></pre>

Execute block for each key and value

**The block takes two**, the key and the value.
```ruby
h.each do |k, v|
  puts k.to_s + "=" + v.to_s
end
```

### Hash#each_key

<pre class="fmrb-sig"><code>each_key() { (untyped key) -&gt; untyped } -&gt; self</code></pre>

Call the block with each key

Without a block, an `Enumerator`. Returns the hash itself.
```ruby
h.each_key { |k| p k }
```

### Hash#each_value

<pre class="fmrb-sig"><code>each_value() { (untyped value) -&gt; untyped } -&gt; self</code></pre>

Run the block for each value

```ruby
h.each_value { |v| p v }
```

### Hash#empty?

<pre class="fmrb-sig"><code>empty?() -&gt; bool</code></pre>

Check if hash is empty

```ruby
return if h.empty?
```

### Hash#has_key?

<pre class="fmrb-sig"><code>has_key?(untyped key) -&gt; bool</code></pre>

Check if specified key exists

How you tell a key holding nil from a key that is not there.
```ruby
if h.has_key?(:name)
```

### Hash#include?

<pre class="fmrb-sig"><code>include?(untyped key) -&gt; bool</code></pre>

Whether it has a key (same as key?)

```ruby
h.include?(:a)
```

### Hash#key?

<pre class="fmrb-sig"><code>key?(untyped key) -&gt; bool</code></pre>

Whether the key is present

The same as `has_key?`.
```ruby
@titles.key?(room)
```

### Hash#has_value?

<pre class="fmrb-sig"><code>has_value?(untyped value) -&gt; bool</code></pre>

Check if specified value exists

It walks the whole hash.
```ruby
if h.has_value?(v)
```

### Hash#inspect

<pre class="fmrb-sig"><code>inspect() -&gt; <a href="../String/">String</a></code></pre>

Return string representation for debugging

```ruby
p h
```

### Hash#key

<pre class="fmrb-sig"><code>key(untyped value) -&gt; (untyped | nil)</code></pre>

Look the key up from the value

Looks the key up from the value; nil when there is none.
```ruby
k = h.key(v)
```

### Hash#keys

<pre class="fmrb-sig"><code>keys() -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

Return all keys as array

It builds a new array.
```ruby
h.keys.each { |k| p k }
```

### Hash#length

<pre class="fmrb-sig"><code>length() -&gt; <a href="../Integer/">Integer</a></code></pre>

Return number of elements in hash

```ruby
n = h.length
```

### Hash#member?

<pre class="fmrb-sig"><code>member?(untyped key) -&gt; bool</code></pre>

Whether it has a key (same as key?)

```ruby
h.member?(:a)
```

### Hash#merge

<pre class="fmrb-sig"><code>merge(Hash other) -&gt; self</code></pre>

Return new hash merged with another hash

**The other side wins on a shared key** -- what you want for overriding
settings.
```ruby
conf = defaults.merge(user)
```

### Hash#merge!

<pre class="fmrb-sig"><code>merge!(
  Hash other,
  *Hash others
) ?{ (untyped key, untyped old, untyped new) -&gt; untyped } -&gt; self</code></pre>

Merge hash destructively

Merges into this hash; any number of hashes. With a block, a shared key gets
the value of `{ |key, old, new| ... }`. **No argument raises ArgumentError**
(CRuby returns the hash).
```ruby
conf.merge!(user)
sum.merge!(add) { |k, a, b| a + b }
```

### Hash#rassoc

<pre class="fmrb-sig"><code>rassoc(untyped value) -&gt; (<a href="../Array/">Array</a>[untyped] | nil)</code></pre>

Return [key, value] for a value

```ruby
{a: 1}.rassoc(1)  #=> [:a, 1]
```

### Hash#rehash

<pre class="fmrb-sig"><code>rehash() -&gt; self</code></pre>

Rebuild the index of the keys

Call it after changing an object used as a key.
```ruby
h.rehash
```

### Hash#reject

<pre class="fmrb-sig"><code>reject() { (untyped key, untyped value) -&gt; untyped } -&gt; Hash[untyped, untyped]</code></pre>

Return a hash of the pairs the block rejects

```ruby
h.reject { |k, v| v.nil? }
```

### Hash#reject!

<pre class="fmrb-sig"><code>reject!() { (untyped key, untyped value) -&gt; untyped } -&gt; (Hash[untyped, untyped] | nil)</code></pre>

Remove the pairs the block accepts

```ruby
h.reject! { |k, v| v == 0 }
```

### Hash#replace

<pre class="fmrb-sig"><code>replace(Hash[untyped, untyped] other) -&gt; self</code></pre>

Replace the contents with another hash

```ruby
h.replace({a: 1})
```

### Hash#select

<pre class="fmrb-sig"><code>select() { (untyped key, untyped value) -&gt; untyped } -&gt; Hash[untyped, untyped]</code></pre>

Return a hash of the pairs the block accepts

**Returns a Hash** (not an array).
```ruby
h.select { |k, v| v > 1 }
```

### Hash#select!

<pre class="fmrb-sig"><code>select!() { (untyped key, untyped value) -&gt; untyped } -&gt; (Hash[untyped, untyped] | nil)</code></pre>

Keep the pairs the block accepts

```ruby
h.select! { |k, v| v > 1 }
```

### Hash#shift

<pre class="fmrb-sig"><code>shift() -&gt; (<a href="../Array/">Array</a>[untyped] | nil)</code></pre>

Remove and return the first pair

```ruby
k, v = h.shift
```

### Hash#size

<pre class="fmrb-sig"><code>size() -&gt; <a href="../Integer/">Integer</a></code></pre>

Return the number of pairs

```ruby
h.size
```

### Hash#store

<pre class="fmrb-sig"><code>store(untyped key, untyped value) -&gt; untyped</code></pre>

Set the value of a key (same as []=)

```ruby
h.store(:a, 1)
```

### Hash#to_h

<pre class="fmrb-sig"><code>to_h() ?{ (untyped key, untyped value) -&gt; <a href="../Array/">Array</a>[untyped] } -&gt; Hash[untyped, untyped]</code></pre>

Return it as a hash

Without a block, the hash itself. The block returns a [key, value] pair, and a
new hash is built from them.
```ruby
h.to_h
inv = h.to_h { |k, v| [v, k] }
```

### Hash#value?

<pre class="fmrb-sig"><code>value?(untyped value) -&gt; bool</code></pre>

Whether it has a value

```ruby
h.value?(1)
```

### Hash#values

<pre class="fmrb-sig"><code>values() -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

Return all values as array

```ruby
h.values.each { |v| p v }
```

### Hash#dig

<pre class="fmrb-sig"><code>dig(untyped key, *untyped keys) -&gt; untyped</code></pre>

Dig through nested hashes and arrays

Gives nil when a step on the way is nil.
```ruby
conf.dig(:screen, :width)
```

### Hash#fetch

<pre class="fmrb-sig"><code>fetch(
  untyped key,
  ?untyped default
) ?{ (untyped key) -&gt; untyped } -&gt; untyped</code></pre>

The value of a key, with a fallback

**A missing key raises KeyError**; with a default or a block, that is
returned instead.
```ruby
w = conf.fetch(:width, 320)
```

### Hash#slice

<pre class="fmrb-sig"><code>slice(*untyped keys) -&gt; Hash[untyped, untyped]</code></pre>

A hash of only the given keys

```ruby
h.slice(:a, :b)
```

### Hash#except

<pre class="fmrb-sig"><code>except(*untyped keys) -&gt; Hash[untyped, untyped]</code></pre>

A hash without the given keys

```ruby
h.except(:secret)
```

### Hash#transform_values

<pre class="fmrb-sig"><code>transform_values() { (untyped value) -&gt; untyped } -&gt; Hash[untyped, untyped]</code></pre>

A new hash with each value mapped

```ruby
h.transform_values { |v| v * 2 }
```

### Hash#transform_keys

<pre class="fmrb-sig"><code>transform_keys() { (untyped key) -&gt; untyped } -&gt; Hash[untyped, untyped]</code></pre>

A new hash with each key mapped

```ruby
h.transform_keys { |k| k.to_s }
```

### Hash#compact

<pre class="fmrb-sig"><code>compact() -&gt; Hash[untyped, untyped]</code></pre>

A hash without the nil values

```ruby
h.compact
```

### Hash#invert

<pre class="fmrb-sig"><code>invert() -&gt; Hash[untyped, untyped]</code></pre>

A hash with keys and values swapped

```ruby
{a: 1}.invert  #=> {1=>:a}
```

### Hash#update

<pre class="fmrb-sig"><code>update(
  Hash other,
  *Hash others
) ?{ (untyped key, untyped old, untyped new) -&gt; untyped } -&gt; self</code></pre>

Merge in place (same as merge!)

```ruby
conf.update(user)
```

---

*Generated from the API signatures (`sig/`) of fmruby-core develop@811ec0b0.*
