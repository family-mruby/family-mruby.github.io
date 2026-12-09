# Enumerator

くり返しを値にしたもの

ブロックを取るメソッドをブロックなしで呼ぶと返る (`each_slice(2)`・`each`・`map`)。
`with_index` でつなぐか、`next` で 1 つずつ取り出す (`next` は中で Fiber を使う)。
```ruby
list.each.with_index(1) do |v, i|
  puts "#{i}: #{v}"
end
e = [10, 20].each
e.next  #=> 10
```

## クラスメソッド

### Enumerator.new

<pre class="fmrb-sig"><code>new() { (untyped yielder) -&gt; untyped } -&gt; Enumerator</code></pre>

ブロックで要素を作る Enumerator

ブロックは受け取った y に `y << 値` で要素を渡す。
```ruby
fib = Enumerator.new do |y|
  a, b = 0, 1
  loop { y << a; a, b = b, a + b }
end
fib.take(5)  #=> [0, 1, 1, 2, 3]
```

## インスタンスメソッド

### Enumerator#with_index

<pre class="fmrb-sig"><code>with_index(?<a href="../Integer/">Integer</a> offset) ?{ (untyped item, <a href="../Integer/">Integer</a> index) -&gt; untyped } -&gt; untyped</code></pre>

番号つきでくり返す

番号は offset (省くと 0) から。
```ruby
names.map.with_index(1) { |n, i| "#{i}.#{n}" }
```

### Enumerator#with_object

<pre class="fmrb-sig"><code>with_object(untyped object) { (untyped item, untyped object) -&gt; untyped } -&gt; untyped</code></pre>

1 つのオブジェクトを持ち回ってくり返す

```ruby
list.each.with_object([]) { |v, a| a << v }
```

### Enumerator#next

<pre class="fmrb-sig"><code>next() -&gt; untyped</code></pre>

次の要素を取り出す

**終わりの後は StopIteration** (`loop` の中なら loop が終わる)。
```ruby
e = [1, 2].each
loop { p e.next }
```

### Enumerator#peek

<pre class="fmrb-sig"><code>peek() -&gt; untyped</code></pre>

次の要素を見る (進めない)

```ruby
e.peek
```

### Enumerator#rewind

<pre class="fmrb-sig"><code>rewind() -&gt; self</code></pre>

最初に戻す

```ruby
e.rewind
```

### Enumerator#size

<pre class="fmrb-sig"><code>size() -&gt; (<a href="../Integer/">Integer</a> | nil)</code></pre>

要素の数 (分からなければ nil)

```ruby
[1, 2].each.size  #=> 2
```

---

*このページは fmruby-core の develop@811ec0b0 の API の型定義 (`sig/`) から自動で作っています。*
