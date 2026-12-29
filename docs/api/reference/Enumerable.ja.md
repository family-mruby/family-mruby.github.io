# Enumerable

each を持つものに混ぜる繰り返しの道具

`Array`・`Hash` が取り込み、`Range` が継承している。`map` は新しい配列を作る (自分を書き換えるのは `collect!`)。ブロックを取るメソッドの多くは、ブロックなしで `Enumerator` を返す (`each_slice(2).to_a`、`each.with_index(1)`)。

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

クラス・範囲・`Regexp` で選ぶのに使う。
```ruby
[1, "a", 2].grep(Integer)  #=> [1, 2]
["a.rb", "b.txt"].grep(/\.rb\z/)
#=> ["a.rb"]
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

合計だけなら `sum` が短い。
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

ブロックは `<=>` を返す。値 1 つで並べるなら `sort_by` が短い。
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

### Enumerable#sort_by

<pre class="fmrb-sig"><code>sort_by() { (untyped item) -&gt; untyped } -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

値で並べかえた配列を返す

```ruby
list.sort_by { |e| e.score }
```

### Enumerable#sum

<pre class="fmrb-sig"><code>sum(?untyped init) ?{ (untyped item) -&gt; untyped } -&gt; untyped</code></pre>

合計を返す

空なら init (省くと 0)。ブロックがあればその値を足す。
```ruby
[1, 2, 3].sum                 #=> 6
items.sum { |e| e.price }
```

### Enumerable#group_by

<pre class="fmrb-sig"><code>group_by() { (untyped item) -&gt; untyped } -&gt; <a href="../Hash/">Hash</a>[untyped, <a href="../Array/">Array</a>[untyped]]</code></pre>

ブロックの値ごとに分けたハッシュを返す

```ruby
[1, 2, 3].group_by { |v| v % 2 }
#=> {1=>[1, 3], 0=>[2]}
```

### Enumerable#each_slice

<pre class="fmrb-sig"><code>each_slice(<a href="../Integer/">Integer</a> n) ?{ (<a href="../Array/">Array</a>[untyped] slice) -&gt; untyped } -&gt; (nil | <a href="../Enumerator/">Enumerator</a>)</code></pre>

n 個ずつに区切って渡す

最後は n 個に満たないことがある。ブロックなしは `Enumerator`。
```ruby
[1, 2, 3].each_slice(2) { |s| p s }
rows = list.each_slice(4).to_a
```

### Enumerable#each_cons

<pre class="fmrb-sig"><code>each_cons(<a href="../Integer/">Integer</a> n) ?{ (<a href="../Array/">Array</a>[untyped] run) -&gt; untyped } -&gt; (nil | <a href="../Enumerator/">Enumerator</a>)</code></pre>

1 つずつずらして n 個ずつ渡す

```ruby
[1, 2, 3].each_cons(2) { |a, b| p b - a }
```

### Enumerable#tally

<pre class="fmrb-sig"><code>tally() -&gt; <a href="../Hash/">Hash</a>[untyped, <a href="../Integer/">Integer</a>]</code></pre>

値ごとの個数のハッシュを返す

```ruby
%w[a b a].tally  #=> {"a"=>2, "b"=>1}
```

### Enumerable#min_by

<pre class="fmrb-sig"><code>min_by() { (untyped item) -&gt; untyped } -&gt; untyped</code></pre>

ブロックの値が最小の要素

```ruby
near = enemies.min_by { |e| e.dist }
```

### Enumerable#max_by

<pre class="fmrb-sig"><code>max_by() { (untyped item) -&gt; untyped } -&gt; untyped</code></pre>

ブロックの値が最大の要素

```ruby
best = scores.max_by { |s| s.points }
```

### Enumerable#minmax

<pre class="fmrb-sig"><code>minmax() ?{ (untyped a, untyped b) -&gt; <a href="../Integer/">Integer</a> } -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

最小と最大を [min, max] で返す

```ruby
lo, hi = [3, 1, 2].minmax
```

### Enumerable#each_with_object

<pre class="fmrb-sig"><code>each_with_object(untyped object) { (untyped item, untyped object) -&gt; untyped } -&gt; untyped</code></pre>

1 つのオブジェクトを持ち回って最後に返す

```ruby
[1, 2].each_with_object([]) do |v, a|
  a << v * 2
end
```

### Enumerable#flat_map

<pre class="fmrb-sig"><code>flat_map() { (untyped item) -&gt; untyped } -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

結果の配列をつなげて返す

```ruby
[[1], [2, 3]].flat_map { |a| a }
```

### Enumerable#filter_map

<pre class="fmrb-sig"><code>filter_map() { (untyped item) -&gt; untyped } -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

偽でない結果だけを集める

```ruby
ids = items.filter_map { |e| e.id if e.ok }
```

### Enumerable#first

<pre class="fmrb-sig"><code>first(?<a href="../Integer/">Integer</a> n) -&gt; untyped</code></pre>

最初の要素、または先頭 n 個

```ruby
(1..9).first(3)  #=> [1, 2, 3]
```

### Enumerable#take

<pre class="fmrb-sig"><code>take(<a href="../Integer/">Integer</a> n) -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

先頭の n 個の配列

```ruby
top = list.take(3)
```

### Enumerable#drop

<pre class="fmrb-sig"><code>drop(<a href="../Integer/">Integer</a> n) -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

先頭の n 個を除いた配列

```ruby
rest = list.drop(1)
```

### Enumerable#take_while

<pre class="fmrb-sig"><code>take_while() { (untyped item) -&gt; untyped } -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

ブロックが真の間の先頭を返す

```ruby
[1, 2, 5, 1].take_while { |v| v < 3 }
```

### Enumerable#drop_while

<pre class="fmrb-sig"><code>drop_while() { (untyped item) -&gt; untyped } -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

ブロックが真の間を除いた残り

```ruby
[1, 2, 5, 1].drop_while { |v| v < 3 }
```

### Enumerable#zip

<pre class="fmrb-sig"><code>zip(*untyped others) -&gt; <a href="../Array/">Array</a>[<a href="../Array/">Array</a>[untyped]]</code></pre>

同じ位置の要素を組にする

```ruby
[1, 2].zip([:a, :b])  #=> [[1, :a], [2, :b]]
```

### Enumerable#find_index

<pre class="fmrb-sig"><code>find_index(?untyped value) ?{ (untyped item) -&gt; untyped } -&gt; (<a href="../Integer/">Integer</a> | nil)</code></pre>

ブロックが真の最初の位置

```ruby
i = list.find_index { |e| e.done }
```

### Enumerable#none?

<pre class="fmrb-sig"><code>none?(?untyped pattern) ?{ (untyped item) -&gt; untyped } -&gt; bool</code></pre>

どれもブロックで真でないか

```ruby
ok = list.none? { |v| v < 0 }
```

### Enumerable#one?

<pre class="fmrb-sig"><code>one?(?untyped pattern) ?{ (untyped item) -&gt; untyped } -&gt; bool</code></pre>

ちょうど 1 つだけ真か

```ruby
list.one? { |v| v.zero? }
```

### Enumerable#count

<pre class="fmrb-sig"><code>count(?untyped value) ?{ (untyped item) -&gt; untyped } -&gt; <a href="../Integer/">Integer</a></code></pre>

数える

引数があればそれと == のもの、ブロックがあれば真のもの。
```ruby
n = list.count { |v| v > 0 }
```

### Enumerable#uniq

<pre class="fmrb-sig"><code>uniq() ?{ (untyped item) -&gt; untyped } -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

重なりを除いた配列

```ruby
names = list.uniq { |e| e.name }
```

### Enumerable#lazy

<pre class="fmrb-sig"><code>lazy() -&gt; <a href="../Enumerator/">Enumerator</a></code></pre>

遅延で処理する Enumerator::Lazy を返す

`map`・`select` などをつないでも、`first` などで取り出すまで計算しない。終わりの無い範囲にも使える。
```ruby
(1..Float::INFINITY).lazy
  .map { |v| v * v }
  .select { |v| v.even? }
  .first(2)  #=> [4, 16]
```

---

*このページは fmruby-core の develop@90c2bb8f の API の型定義 (`sig/`) から自動で作っています。*
