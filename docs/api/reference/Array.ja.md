# Array

要素を並べた配列

`Enumerable` を取り込む。この端末で `a[i], a[j] = a[j], a[i]` は動かない (入れかえは一時変数で)。ブロックを取るメソッドは 1 回の呼び出しが約 0.4ms なので、毎フレーム回る所では
`while` に書く。ここに載せているのは `push`・`each`・`include?` など、アプリが使う分。

## クラスメソッド

### Array.new

<pre class="fmrb-sig"><code>new(?<a href="../Integer/">Integer</a> size, ?untyped object) -&gt; Array</code></pre>

配列を作る

**大きさを決めて確保しておく**と、伸ばしながら使うより速い。
2 つめは中身の初期値。
```ruby
a = Array.new
b = Array.new(16, 0)
```

## インスタンスメソッド

### Array#*

<pre class="fmrb-sig"><code>*(<a href="../Integer/">Integer</a> | <a href="../String/">String</a> count_or_separator) -&gt; (Array[untyped] | <a href="../String/">String</a>)</code></pre>

くり返すか、区切りでつなぐ

数なら要素をくり返した配列、文字列なら `join` と同じ。
```ruby
[0] * 3         #=> [0, 0, 0]
[1, 2] * ","    #=> "1,2"
```

### Array#<<

<pre class="fmrb-sig"><code>&lt;&lt;(untyped object) -&gt; self</code></pre>

末尾に 1 つ足す

```ruby
a << 1
```

### Array#[]=

<pre class="fmrb-sig"><code>[]=(<a href="../Integer/">Integer</a> index, untyped value) -&gt; untyped
[]=(<a href="../Integer/">Integer</a> start, <a href="../Integer/">Integer</a> length, untyped value) -&gt; untyped</code></pre>

その位置に要素を入れる

**a[i], a[j] = a[j], a[i] は動かない** (picoruby の既知の不具合)。入れかえは一時変数で書く。
```ruby
a[0] = 1
t = a[i]; a[i] = a[j]; a[j] = t
```

### Array#[]

<pre class="fmrb-sig"><code>[](<a href="../Integer/">Integer</a> index) -&gt; untyped</code></pre>

その位置の要素を返す

**負の数は末尾から**。範囲の外は nil で、例外にはならない。
```ruby
a[0]
a[-1]
```

### Array#&

<pre class="fmrb-sig"><code>&amp;(Array other) -&gt; self</code></pre>

両方にあるものだけの配列

両方にあるものだけを集める。
```ruby
[1, 2, 3] & [2, 3, 4]  #=> [2, 3]
```

### Array#+

<pre class="fmrb-sig"><code>+(Array other) -&gt; Array</code></pre>

配列をつなげる

**新しい配列ができる**。継ぎ足すだけなら `push`。
```ruby
c = a + b
```

### Array#-

<pre class="fmrb-sig"><code>-(Array other) -&gt; self</code></pre>

指定の要素を除いた配列を返す

相手にあるものを取り除く。
```ruby
[1, 2, 3] - [2]  #=> [1, 3]
```

### Array#append

<pre class="fmrb-sig"><code>append(*untyped objects) -&gt; self</code></pre>

末尾に足す (push と同じ)

```ruby
a.append(1, 2)
```

### Array#assoc

<pre class="fmrb-sig"><code>assoc(untyped key) -&gt; (Array[untyped] | nil)</code></pre>

先頭がその値の要素 (配列) を探す

```ruby
[[1, :a], [2, :b]].assoc(2)
#=> [2, :b]
```

### Array#bsearch

<pre class="fmrb-sig"><code>bsearch() { (untyped element) -&gt; untyped } -&gt; untyped</code></pre>

並んだ配列を二分探索する

**並べてある配列だけ**。ブロックが true になる最初の要素、無ければ nil。
```ruby
[1, 3, 5].bsearch { |x| x >= 3 }  #=> 3
```

### Array#bsearch_index

<pre class="fmrb-sig"><code>bsearch_index() { (untyped element) -&gt; untyped } -&gt; (<a href="../Integer/">Integer</a> | nil)</code></pre>

二分探索して位置を返す

```ruby
i = a.bsearch_index { |x| x >= v }
```

### Array#combination

<pre class="fmrb-sig"><code>combination(<a href="../Integer/">Integer</a> n) { (Array[untyped] combination) -&gt; untyped } -&gt; self</code></pre>

n 個の組み合わせごとにブロックを実行する

ブロックなしは `Enumerator` を返す。
```ruby
[1, 2, 3].combination(2) { |c| p c }
```

### Array#compact

<pre class="fmrb-sig"><code>compact() -&gt; Array[untyped]</code></pre>

nil を除いた配列を返す

```ruby
[1, nil, 2].compact  #=> [1, 2]
```

### Array#compact!

<pre class="fmrb-sig"><code>compact!() -&gt; (Array[untyped] | nil)</code></pre>

nil を除く (自分を書き換える)

```ruby
a.compact!
```

### Array#concat

<pre class="fmrb-sig"><code>concat(Array[untyped] other) -&gt; self</code></pre>

別の配列の要素を末尾に足す

**配列は 1 つだけ**渡せる (2 つ以上は ArgumentError)。
```ruby
a.concat([3, 4])
```

### Array#delete

<pre class="fmrb-sig"><code>delete(untyped object) -&gt; untyped</code></pre>

その値の要素を全部除く

除いた値を返す。無ければ nil。
```ruby
a.delete(:x)
```

### Array#difference

<pre class="fmrb-sig"><code>difference(*Array[untyped] others) -&gt; Array[untyped]</code></pre>

他の配列に無い要素の配列を返す

```ruby
[1, 2, 3].difference([2])  #=> [1, 3]
```

### Array#dig

<pre class="fmrb-sig"><code>dig(*untyped keys) -&gt; untyped</code></pre>

入れ子をたどって値を取る

途中が nil なら nil を返す (例外にならない)。
```ruby
data.dig(0, :name)
```

### Array#fetch

<pre class="fmrb-sig"><code>fetch(<a href="../Integer/">Integer</a> index, ?untyped default) -&gt; untyped</code></pre>

位置の要素を取る。無ければ既定の値

範囲の外で既定の値も無いと IndexError。
```ruby
a.fetch(5, 0)
```

### Array#fetch_values

<pre class="fmrb-sig"><code>fetch_values(*<a href="../Integer/">Integer</a> indexes) -&gt; Array[untyped]</code></pre>

いくつかの位置の要素を取る

```ruby
a.fetch_values(0, 2)
```

### Array#fill

<pre class="fmrb-sig"><code>fill(untyped value, ?<a href="../Integer/">Integer</a> start, ?<a href="../Integer/">Integer</a> length) -&gt; self</code></pre>

要素を同じ値で埋める

```ruby
Array.new(4).fill(0)  #=> [0, 0, 0, 0]
```

### Array#filter!

<pre class="fmrb-sig"><code>filter!() { (untyped element) -&gt; untyped } -&gt; (Array[untyped] | nil)</code></pre>

ブロックが真の要素だけ残す (select! と同じ)

```ruby
a.filter! { |x| x > 0 }
```

### Array#find

<pre class="fmrb-sig"><code>find() { (untyped element) -&gt; untyped } -&gt; untyped</code></pre>

ブロックが真になる最初の要素を返す

```ruby
a.find { |e| e.id == id }
```

### Array#flatten

<pre class="fmrb-sig"><code>flatten(?<a href="../Integer/">Integer</a> depth) -&gt; Array[untyped]</code></pre>

入れ子をならした配列を返す

```ruby
[1, [2, [3]]].flatten  #=> [1, 2, 3]
```

### Array#flatten!

<pre class="fmrb-sig"><code>flatten!(?<a href="../Integer/">Integer</a> depth) -&gt; (Array[untyped] | nil)</code></pre>

入れ子をならす (自分を書き換える)

```ruby
a.flatten!
```

### Array#index

<pre class="fmrb-sig"><code>index(?untyped object) ?{ (untyped element) -&gt; untyped } -&gt; (<a href="../Integer/">Integer</a> | nil)</code></pre>

値が最初にある位置を返す

値かブロックのどちらかで探す。無ければ nil。
```ruby
[3, 4, 5].index(5)              #=> 2
[3, 4, 5].index { |x| x > 3 }  #=> 1
```

### Array#insert

<pre class="fmrb-sig"><code>insert(<a href="../Integer/">Integer</a> index, *untyped objects) -&gt; self</code></pre>

指定した位置に要素を入れる

```ruby
[1, 3].insert(1, 2)  #=> [1, 2, 3]
```

### Array#intersect?

<pre class="fmrb-sig"><code>intersect?(Array[untyped] other) -&gt; bool</code></pre>

共通の要素があるか

```ruby
[1, 2].intersect?([2, 3])  #=> true
```

### Array#intersection

<pre class="fmrb-sig"><code>intersection(*Array[untyped] others) -&gt; Array[untyped]</code></pre>

共通の要素の配列を返す

```ruby
[1, 2].intersection([2, 3])  #=> [2]
```

### Array#keep_if

<pre class="fmrb-sig"><code>keep_if() { (untyped element) -&gt; untyped } -&gt; self</code></pre>

ブロックが真の要素だけ残す

```ruby
a.keep_if { |x| x.alive? }
```

### Array#map!

<pre class="fmrb-sig"><code>map!() { (untyped element) -&gt; untyped } -&gt; self</code></pre>

要素をブロックの結果に置き換える

```ruby
a.map! { |v| v * 2 }
```

### Array#pack

<pre class="fmrb-sig"><code>pack(<a href="../String/">String</a> template) -&gt; <a href="../String/">String</a></code></pre>

数の配列を書式でバイト列にする

C (1 バイト)・n/N (ビッグエンディアン 16/32 ビット)・v/V (リトル)・a/A (文字列) など。戻すのは `String#unpack`。
```ruby
[65, 66].pack("C*")  #=> "AB"
[w, h].pack("nn")
```

### Array#permutation

<pre class="fmrb-sig"><code>permutation(?<a href="../Integer/">Integer</a> n) { (Array[untyped] permutation) -&gt; untyped } -&gt; self</code></pre>

順列ごとにブロックを実行する

ブロックなしは `Enumerator` を返す。
```ruby
[1, 2].permutation { |q| p q }
```

### Array#prepend

<pre class="fmrb-sig"><code>prepend(*untyped objects) -&gt; self</code></pre>

先頭に足す (unshift と同じ)

```ruby
a.prepend(0)
```

### Array#product

<pre class="fmrb-sig"><code>product(*Array[untyped] others) -&gt; Array[untyped]</code></pre>

全部の組の配列を返す

```ruby
[1, 2].product([3])
#=> [[1, 3], [2, 3]]
```

### Array#push

<pre class="fmrb-sig"><code>push(untyped object) -&gt; Array</code></pre>

末尾に要素を足す

`<<` と同じ。自分が返るのでつなげられる。
```ruby
a.push(1)
a << 1
```

### Array#all?

<pre class="fmrb-sig"><code>all?(*untyped patterns) -&gt; bool
all?(*untyped patterns) { (untyped element) -&gt; untyped } -&gt; bool</code></pre>

ぜんぶ真かどうか

```ruby
ok = a.all? { |v| v > 0 }
```

### Array#at

<pre class="fmrb-sig"><code>at(<a href="../Integer/">Integer</a> index) -&gt; untyped</code></pre>

その位置の要素を返す

`[]` と同じ。
```ruby
a.at(2)
```

### Array#clear

<pre class="fmrb-sig"><code>clear() -&gt; Array</code></pre>

配列を空にする

**同じ配列を空にする**ので、他から持たれていても効く。
```ruby
a.clear
```

### Array#collect!

<pre class="fmrb-sig"><code>collect!() { (untyped element) -&gt; untyped } -&gt; Array[untyped]</code></pre>

要素ごとの結果で自分を置き換える

**自分を書き換える**。新しい配列は作らない。
```ruby
a.collect! { |v| v * 2 }
```

### Array#count

<pre class="fmrb-sig"><code>count(?untyped object) ?{ (untyped element) -&gt; untyped } -&gt; <a href="../Integer/">Integer</a></code></pre>

要素の数を返す

引数なしは `length` と同じ。値を渡すとそれと == の要素の数、ブロックを渡すとブロックが真になった要素の数。
```ruby
n = a.count
twos = a.count(2)
big = a.count { |v| v > 10 }
```

### Array#delete_at

<pre class="fmrb-sig"><code>delete_at(<a href="../Integer/">Integer</a> index) -&gt; untyped</code></pre>

その位置の要素を消す

**後ろが詰まる**ので、回しながら消すと飛ばす。後ろから消す。
```ruby
v = a.delete_at(0)
```

### Array#delete_if

<pre class="fmrb-sig"><code>delete_if() { (untyped element) -&gt; untyped } -&gt; self</code></pre>

ブロックが真になる要素を消す

```ruby
a.delete_if { |v| v.nil? }
```

### Array#each

<pre class="fmrb-sig"><code>each() { (untyped element) -&gt; untyped } -&gt; self</code></pre>

要素ごとにブロックを実行する

**ブロック呼び出しは 1 回 0.4ms**。毎フレーム回る所では `while` と添字で書く方が速い。
```ruby
a.each do |v|
  draw(v)
end
```

### Array#each_index

<pre class="fmrb-sig"><code>each_index() { (<a href="../Integer/">Integer</a> index) -&gt; untyped } -&gt; self</code></pre>

添字ごとにブロックを実行する

```ruby
a.each_index { |i| p i }
```

### Array#empty?

<pre class="fmrb-sig"><code>empty?() -&gt; bool</code></pre>

配列が空かどうか

```ruby
return if a.empty?
```

### Array#first

<pre class="fmrb-sig"><code>first() -&gt; untyped</code></pre>

先頭の要素を返す

空なら nil。
```ruby
v = a.first
```

### Array#include?

<pre class="fmrb-sig"><code>include?(untyped object) -&gt; bool</code></pre>

その要素を含むかどうか

**前から順に見る**ので、長い配列では重い。回数が多いなら Hash を使う。
```ruby
if a.include?(v)
```

### Array#inspect

<pre class="fmrb-sig"><code>inspect() -&gt; <a href="../String/">String</a></code></pre>

中身が分かる形の文字列を返す

```ruby
p a
```

### Array#join

<pre class="fmrb-sig"><code>join(?<a href="../String/">String</a> separator) -&gt; <a href="../String/">String</a></code></pre>

要素をつないだ文字列を返す

```ruby
a.join(", ")
```

### Array#last

<pre class="fmrb-sig"><code>last() -&gt; untyped</code></pre>

末尾の要素を返す

空なら nil。
```ruby
v = a.last
```

### Array#length

<pre class="fmrb-sig"><code>length() -&gt; <a href="../Integer/">Integer</a></code></pre>

要素の数を返す

```ruby
n = a.length
```

### Array#max

<pre class="fmrb-sig"><code>max() -&gt; untyped
max() { (untyped left, untyped right) -&gt; untyped } -&gt; untyped</code></pre>

一番大きい要素

空なら nil。
```ruby
v = a.max
```

### Array#min

<pre class="fmrb-sig"><code>min() -&gt; untyped
min() { (untyped left, untyped right) -&gt; untyped } -&gt; untyped</code></pre>

一番小さい要素

空なら nil。
```ruby
v = a.min
```

### Array#pop

<pre class="fmrb-sig"><code>pop(?<a href="../Integer/">Integer</a> count) -&gt; (untyped | self)</code></pre>

末尾の要素を取り出す

**末尾から**取り出す。数を渡すとその数だけ配列で返る。
```ruby
v = a.pop
vs = a.pop(2)
```

### Array#rassoc

<pre class="fmrb-sig"><code>rassoc(untyped value) -&gt; (Array[untyped] | nil)</code></pre>

2 番目がその値の要素 (配列) を探す

```ruby
pairs.rassoc(:b)
```

### Array#reject

<pre class="fmrb-sig"><code>reject() { (untyped element) -&gt; untyped } -&gt; self</code></pre>

ブロックが真の要素を除いた配列を返す

**真になったものを捨てる**。残したいものを書くなら `all?` ではなく条件を反転する。
```ruby
a.reject { |v| v < 0 }
```

### Array#reject!

<pre class="fmrb-sig"><code>reject!() { (untyped element) -&gt; untyped } -&gt; self</code></pre>

ブロックが真の要素を自分から消す

**自分を書き換える**。
```ruby
a.reject! { |v| v.nil? }
```

### Array#repeated_combination

<pre class="fmrb-sig"><code>repeated_combination(<a href="../Integer/">Integer</a> n) { (Array[untyped] combination) -&gt; untyped } -&gt; self</code></pre>

重複ありの組み合わせごとに実行する

```ruby
[1, 2].repeated_combination(2) do |c|
  p c
end
```

### Array#repeated_permutation

<pre class="fmrb-sig"><code>repeated_permutation(<a href="../Integer/">Integer</a> n) { (Array[untyped] permutation) -&gt; untyped } -&gt; self</code></pre>

重複ありの順列ごとに実行する

```ruby
[0, 1].repeated_permutation(3) do |b|
  p b
end
```

### Array#replace

<pre class="fmrb-sig"><code>replace(Array[untyped] other) -&gt; self</code></pre>

中身を別の配列と入れ替える

```ruby
a.replace([1, 2])
```

### Array#reverse

<pre class="fmrb-sig"><code>reverse() -&gt; Array[untyped]</code></pre>

逆の順にした配列を返す

```ruby
[1, 2, 3].reverse  #=> [3, 2, 1]
```

### Array#reverse!

<pre class="fmrb-sig"><code>reverse!() -&gt; self</code></pre>

逆の順にする (自分を書き換える)

```ruby
a.reverse!
```

### Array#reverse_each

<pre class="fmrb-sig"><code>reverse_each() { (untyped element) -&gt; untyped } -&gt; self</code></pre>

後ろから順にブロックを実行する

ブロックなしは `Enumerator` を返す。
```ruby
a.reverse_each { |v| p v }
```

### Array#rfind

<pre class="fmrb-sig"><code>rfind() { (untyped element) -&gt; untyped } -&gt; untyped</code></pre>

後ろから探してブロックが真の要素を返す

```ruby
[1, 2, 3].rfind { |x| x < 3 }  #=> 2
```

### Array#rindex

<pre class="fmrb-sig"><code>rindex(?untyped object) ?{ (untyped element) -&gt; untyped } -&gt; (<a href="../Integer/">Integer</a> | nil)</code></pre>

値が最後にある位置を返す

```ruby
[1, 2, 1].rindex(1)  #=> 2
```

### Array#rotate

<pre class="fmrb-sig"><code>rotate(?<a href="../Integer/">Integer</a> count) -&gt; Array[untyped]</code></pre>

要素を回した配列を返す

```ruby
[1, 2, 3].rotate  #=> [2, 3, 1]
```

### Array#rotate!

<pre class="fmrb-sig"><code>rotate!(?<a href="../Integer/">Integer</a> count) -&gt; self</code></pre>

要素を回す (自分を書き換える)

```ruby
queue.rotate!
```

### Array#select

<pre class="fmrb-sig"><code>select() { (untyped element) -&gt; untyped } -&gt; Array[untyped]</code></pre>

当てはまる要素だけを新しい配列で返す

ブロックが真を返した要素を集めた**新しい配列**を返す (もとの配列は変わらない)。ブロックなしは `Enumerator` を返す。
```ruby
ids = ids.select { |i| ok?(i) }
```

### Array#select!

<pre class="fmrb-sig"><code>select!() { (untyped element) -&gt; untyped } -&gt; (Array[untyped] | nil)</code></pre>

ブロックが真の要素だけ残す

何も除かなかったときは nil。
```ruby
a.select! { |x| x > 0 }
```

### Array#shift

<pre class="fmrb-sig"><code>shift(?<a href="../Integer/">Integer</a> count) -&gt; (untyped | self)</code></pre>

先頭の要素を取り出す

**先頭から**取り出す。待ち行列に使う。
```ruby
v = a.shift
```

### Array#size

<pre class="fmrb-sig"><code>size() -&gt; <a href="../Integer/">Integer</a></code></pre>

要素の数を返す (length と同じ)

```ruby
a.size
```

### Array#slice!

<pre class="fmrb-sig"><code>slice!(untyped index_or_range, ?<a href="../Integer/">Integer</a> length) -&gt; untyped</code></pre>

切り出して、その分を除く

```ruby
a.slice!(0, 2)
```

### Array#shuffle

<pre class="fmrb-sig"><code>shuffle(?random: <a href="../Random/">Random</a>) -&gt; Array[untyped]</code></pre>

混ぜた配列を返す

要素の順を乱数で混ぜた新しい配列。`random:` に `Random` を渡すとその並びで混ぜる
(種を固定すれば同じ混ぜ方になる)。省くと `rand` と同じ既定の並び。
```ruby
deck = cards.shuffle
```

### Array#shuffle!

<pre class="fmrb-sig"><code>shuffle!(?random: <a href="../Random/">Random</a>) -&gt; self</code></pre>

自分を混ぜる

`shuffle` と同じ混ぜ方で、自分の順を変える。
```ruby
deck.shuffle!
```

### Array#sample

<pre class="fmrb-sig"><code>sample(?<a href="../Integer/">Integer</a> n, ?random: <a href="../Random/">Random</a>) -&gt; untyped</code></pre>

乱数で要素を選ぶ

n を省くと 1 つ (空なら nil)。n を渡すと、違う位置から n 個を選んだ配列 (要素の数まで)。
`random:` は `shuffle` と同じ。
```ruby
c = colors.sample
two = colors.sample(2)
```

### Array#sort

<pre class="fmrb-sig"><code>sort() -&gt; self
sort() { (untyped left, untyped right) -&gt; untyped } -&gt; self</code></pre>

並べ替えた配列を返す

**比べられないものが混ざると落ちる** (数と文字列など)。
```ruby
b = a.sort
```

### Array#sort!

<pre class="fmrb-sig"><code>sort!() -&gt; self
sort!() { (untyped left, untyped right) -&gt; untyped } -&gt; self</code></pre>

自分自身を並べ替える

**自分を並べ替える**。
```ruby
a.sort!
```

### Array#slice

<pre class="fmrb-sig"><code>slice(untyped index_or_range) -&gt; untyped</code></pre>

部分配列を返す

```ruby
a.slice(1, 2)
```

### Array#to_h

<pre class="fmrb-sig"><code>to_h() -&gt; <a href="../Hash/">Hash</a>[untyped, untyped]</code></pre>

[キー, 値] の配列からハッシュを作る

```ruby
[[:a, 1]].to_h  #=> {a: 1}
```

### Array#transpose

<pre class="fmrb-sig"><code>transpose() -&gt; Array[untyped]</code></pre>

行と列を入れ替える

```ruby
[[1, 2], [3, 4]].transpose
#=> [[1, 3], [2, 4]]
```

### Array#union

<pre class="fmrb-sig"><code>union(*Array[untyped] others) -&gt; Array[untyped]</code></pre>

重ならないようにまとめた配列を返す

```ruby
[1, 2].union([2, 3])  #=> [1, 2, 3]
```

### Array#uniq

<pre class="fmrb-sig"><code>uniq() -&gt; self</code></pre>

重複を取り除いた配列を返す

**同じものを 1 つに**。順は最初に出た方が残る。
```ruby
b = a.uniq
```

### Array#uniq!

<pre class="fmrb-sig"><code>uniq!() -&gt; self</code></pre>

重複を自分から取り除く

**変わらなければ nil**。
```ruby
a.uniq!
```

### Array#unshift

<pre class="fmrb-sig"><code>unshift(untyped object) -&gt; Array</code></pre>

先頭に要素を足す

**先頭に足す**ので、後ろがぜんぶずれる。
```ruby
a.unshift(0)
```

### Array#values_at

<pre class="fmrb-sig"><code>values_at(*<a href="../Integer/">Integer</a> indexes) -&gt; Array[untyped]</code></pre>

いくつかの位置の要素を返す

```ruby
[1, 2, 3].values_at(0, 2)  #=> [1, 3]
```

### Array#|

<pre class="fmrb-sig"><code>|(Array other) -&gt; Array</code></pre>

つないで重複を消した配列

つないで重複を消す。
```ruby
[1, 2] | [2, 3]  #=> [1, 2, 3]
```

---

*このページは fmruby-core の develop@90c2bb8f の API の型定義 (`sig/`) から自動で作っています。*
