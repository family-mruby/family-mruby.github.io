# Enumerable

each を持つものに混ぜる繰り返しの道具

`Array`・`Hash` が取り込み、`Range` が継承している。ここに載せているのは `each`・
`each_with_index`・`map`・`to_a`。`map` は新しい配列を作る (自分を書き換えるのは `collect!`)。

## インスタンスメソッド

### Enumerable#all?

<pre class="fmrb-sig"><code>all?() { (untyped item) -&gt; untyped } -&gt; bool</code></pre>

全部がブロックで真か

```ruby
ok = list.all? { |v| v > 0 }
```

### Enumerable#any?

<pre class="fmrb-sig"><code>any?() { (untyped item) -&gt; untyped } -&gt; bool</code></pre>

どれかがブロックで真か

```ruby
hit = list.any? { |v| v.zero? }
```

### Enumerable#collect

<pre class="fmrb-sig"><code>collect() { (untyped item) -&gt; untyped } -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

要素ごとの結果を集める (map と同じ)

```ruby
b = a.collect { |v| v + 1 }
```

### Enumerable#detect

<pre class="fmrb-sig"><code>detect() { (untyped item) -&gt; untyped } -&gt; untyped</code></pre>

ブロックが真の最初の要素 (find と同じ)

```ruby
e = list.detect { |v| v > 3 }
```

### Enumerable#each

<pre class="fmrb-sig"><code>each() { (untyped item) -&gt; untyped } -&gt; untyped</code></pre>

要素ごとにブロックを実行する

```ruby
obj.each { |v| p v }
```

### Enumerable#each_with_index

<pre class="fmrb-sig"><code>each_with_index() { (untyped item, <a href="../Integer/">Integer</a> index) -&gt; untyped } -&gt; untyped</code></pre>

要素と番号でブロックを実行する

**ブロックは値と番号の 2 つ**を受け取る。
```ruby
a.each_with_index do |v, i|
  draw(i, v)
end
```

### Enumerable#entries

<pre class="fmrb-sig"><code>entries() -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

配列にする (to_a と同じ)

```ruby
(1..3).entries  #=> [1, 2, 3]
```

### Enumerable#find

<pre class="fmrb-sig"><code>find() { (untyped item) -&gt; untyped } -&gt; untyped</code></pre>

ブロックが真になる最初の要素を返す

無ければ nil。
```ruby
e = list.find { |v| v > 3 }
```

### Enumerable#find_all

<pre class="fmrb-sig"><code>find_all() { (untyped item) -&gt; untyped } -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

ブロックが真の要素の配列 (select と同じ)

```ruby
big = list.find_all { |v| v > 3 }
```

### Enumerable#grep

<pre class="fmrb-sig"><code>grep(untyped pattern) -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

=== で一致する要素の配列を返す

クラスや範囲で選ぶのに使う (Regexp は無い)。
```ruby
[1, "a", 2].grep(Integer)  #=> [1, 2]
```

### Enumerable#include?

<pre class="fmrb-sig"><code>include?(untyped object) -&gt; bool</code></pre>

その値を含むか

```ruby
(1..9).include?(5)
```

### Enumerable#inject

<pre class="fmrb-sig"><code>inject(?untyped initial) ?{ (untyped memo, untyped item) -&gt; untyped } -&gt; untyped</code></pre>

要素を順にまとめた 1 つの値を返す

合計は `inject(:+)` (`sum` は無い)。
```ruby
[1, 2, 3].inject(:+)            #=> 6
a.inject(0) { |s, v| s + v }
```

### Enumerable#map

<pre class="fmrb-sig"><code>map() { (untyped item) -&gt; untyped } -&gt; <a href="../Array/">Array</a></code></pre>

要素ごとの結果を集めた配列を返す

**新しい配列ができる**。自分を書き換えるなら `collect!`。
```ruby
b = a.map { |v| v * 2 }
```

### Enumerable#max

<pre class="fmrb-sig"><code>max() ?{ (untyped a, untyped b) -&gt; <a href="../Integer/">Integer</a> } -&gt; untyped</code></pre>

一番大きい要素を返す

個数の引数 (`max(2)`) は取らない。
```ruby
list.max
```

### Enumerable#member?

<pre class="fmrb-sig"><code>member?(untyped object) -&gt; bool</code></pre>

その値を含むか (include? と同じ)

```ruby
(1..9).member?(5)
```

### Enumerable#min

<pre class="fmrb-sig"><code>min() ?{ (untyped a, untyped b) -&gt; <a href="../Integer/">Integer</a> } -&gt; untyped</code></pre>

一番小さい要素を返す

```ruby
list.min
```

### Enumerable#partition

<pre class="fmrb-sig"><code>partition() { (untyped item) -&gt; untyped } -&gt; <a href="../Array/">Array</a>[<a href="../Array/">Array</a>[untyped]]</code></pre>

ブロックの真と偽で 2 つの配列に分ける

```ruby
yes, no = a.partition { |v| v > 1 }
```

### Enumerable#reduce

<pre class="fmrb-sig"><code>reduce(?untyped initial) ?{ (untyped memo, untyped item) -&gt; untyped } -&gt; untyped</code></pre>

要素を順にまとめる (inject と同じ)

```ruby
a.reduce(:+)
```

### Enumerable#reject

<pre class="fmrb-sig"><code>reject() { (untyped item) -&gt; untyped } -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

ブロックが偽の要素の配列を返す

```ruby
odd = (1..9).reject { |v| v % 2 == 0 }
```

### Enumerable#select

<pre class="fmrb-sig"><code>select() { (untyped item) -&gt; untyped } -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

ブロックが真の要素の配列を返す

```ruby
big = (1..9).select { |v| v > 5 }
```

### Enumerable#sort

<pre class="fmrb-sig"><code>sort() ?{ (untyped a, untyped b) -&gt; <a href="../Integer/">Integer</a> } -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

並べた配列を返す

`sort_by` は無いので、ブロックで `<=>` を返す。
```ruby
list.sort
h.sort { |a, b| a[1] <=> b[1] }
```

### Enumerable#to_a

<pre class="fmrb-sig"><code>to_a() -&gt; <a href="../Array/">Array</a></code></pre>

配列にする

```ruby
a = obj.to_a
```

---

*このページは fmruby-core の develop@5d436252 の API の型定義 (`sig/`) から自動で作っています。*
