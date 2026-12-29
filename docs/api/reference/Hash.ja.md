# Hash

キーで値を引く表

`Enumerable` を取り込む。`[]` で無いキーを読むと nil (例外にならない)。無いときの値を決めるなら `fetch(key, 既定値)` か `Hash.new(既定値)`。String のキーと Symbol のキーは別物。

## クラスメソッド

### Hash.new

<pre class="fmrb-sig"><code>new(?untyped default) ?{ (Hash[untyped, untyped] hash, untyped key) -&gt; untyped } -&gt; Hash</code></pre>

空の Hash を作る

既定値を渡すと、無いキーを読んだときにそれが返る (数え上げに使う)。ブロックを渡すと、無いキーのたびに `{ |h, k| ... }` の値が返る。
**既定値は 1 つを使い回す**ので、配列や文字列を渡すと全部のキーで同じ物になる。そのときはブロックで作る。
```ruby
count = Hash.new(0)
count[:a] += 1
lists = Hash.new { |h, k| h[k] = [] }
```

## インスタンスメソッド

### Hash#==

<pre class="fmrb-sig"><code>==(untyped other) -&gt; bool</code></pre>

等しいかどうか

```ruby
if h == other
```

### Hash#[]

<pre class="fmrb-sig"><code>[](untyped key) -&gt; untyped</code></pre>

そのキーの値を返す

**無いキーは nil**。落ちない。
```ruby
h[:name]
h["name"]
```

### Hash#[]=

<pre class="fmrb-sig"><code>[]=(untyped key, untyped value) -&gt; self</code></pre>

そのキーに値を入れる

**キーは文字列と Symbol で別物**。混ぜると引けなくなる。
```ruby
h[:name] = "a"
```

### Hash#assoc

<pre class="fmrb-sig"><code>assoc(untyped key) -&gt; (<a href="../Array/">Array</a>[untyped] | nil)</code></pre>

キーがあれば [キー, 値] を返す

```ruby
{a: 1}.assoc(:a)  #=> [:a, 1]
```

### Hash#clear

<pre class="fmrb-sig"><code>clear() -&gt; Hash</code></pre>

ハッシュを空にする

```ruby
h.clear
```

### Hash#default

<pre class="fmrb-sig"><code>default() -&gt; untyped</code></pre>

無いキーで返す既定の値

```ruby
Hash.new(0).default  #=> 0
```

### Hash#default=

<pre class="fmrb-sig"><code>default=(untyped value) -&gt; untyped</code></pre>

無いキーで返す値を決める

```ruby
h.default = 0
```

### Hash#default_proc

<pre class="fmrb-sig"><code>default_proc() -&gt; (<a href="../Proc/">Proc</a> | nil)</code></pre>

無いキーで呼ぶブロックを返す

```ruby
h.default_proc
```

### Hash#default_proc=

<pre class="fmrb-sig"><code>default_proc=(<a href="../Proc/">Proc</a> | nil block) -&gt; (<a href="../Proc/">Proc</a> | nil)</code></pre>

無いキーで呼ぶブロックを決める

```ruby
h.default_proc = proc_obj
```

### Hash#delete

<pre class="fmrb-sig"><code>delete(untyped key) -&gt; (untyped | nil)</code></pre>

そのキーを消す

消した値が返る。無ければ nil。
```ruby
v = h.delete(:name)
```

### Hash#each

<pre class="fmrb-sig"><code>each() { (untyped key, untyped value) -&gt; untyped } -&gt; self</code></pre>

キーと値の組ごとにブロックを実行する

**ブロックはキーと値の 2 つ**を受け取る。
```ruby
h.each do |k, v|
  puts k.to_s + "=" + v.to_s
end
```

### Hash#each_key

<pre class="fmrb-sig"><code>each_key() { (untyped key) -&gt; untyped } -&gt; self</code></pre>

キーを 1 つずつ渡す

ブロックなしは `Enumerator` を返す。自分自身を返す。
```ruby
h.each_key { |k| p k }
```

### Hash#each_value

<pre class="fmrb-sig"><code>each_value() { (untyped value) -&gt; untyped } -&gt; self</code></pre>

値ごとにブロックを実行する

```ruby
h.each_value { |v| p v }
```

### Hash#empty?

<pre class="fmrb-sig"><code>empty?() -&gt; bool</code></pre>

ハッシュが空かどうか

```ruby
return if h.empty?
```

### Hash#has_key?

<pre class="fmrb-sig"><code>has_key?(untyped key) -&gt; bool</code></pre>

そのキーがあるかどうか

**値が nil のキー**と、キーが無いのを見分けるときに使う。
```ruby
if h.has_key?(:name)
```

### Hash#include?

<pre class="fmrb-sig"><code>include?(untyped key) -&gt; bool</code></pre>

キーがあるか (key? と同じ)

```ruby
h.include?(:a)
```

### Hash#key?

<pre class="fmrb-sig"><code>key?(untyped key) -&gt; bool</code></pre>

そのキーがあるか

`has_key?` と同じ。
```ruby
@titles.key?(room)
```

### Hash#has_value?

<pre class="fmrb-sig"><code>has_value?(untyped value) -&gt; bool</code></pre>

その値があるかどうか

全部見るので重い。
```ruby
if h.has_value?(v)
```

### Hash#inspect

<pre class="fmrb-sig"><code>inspect() -&gt; <a href="../String/">String</a></code></pre>

中身が分かる形の文字列を返す

```ruby
p h
```

### Hash#key

<pre class="fmrb-sig"><code>key(untyped value) -&gt; (untyped | nil)</code></pre>

値からキーを逆に引く

値からキーを逆に引く。無ければ nil。
```ruby
k = h.key(v)
```

### Hash#keys

<pre class="fmrb-sig"><code>keys() -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

キーを全部配列で返す

**新しい配列ができる**。
```ruby
h.keys.each { |k| p k }
```

### Hash#length

<pre class="fmrb-sig"><code>length() -&gt; <a href="../Integer/">Integer</a></code></pre>

要素の数を返す

```ruby
n = h.length
```

### Hash#member?

<pre class="fmrb-sig"><code>member?(untyped key) -&gt; bool</code></pre>

キーがあるか (key? と同じ)

```ruby
h.member?(:a)
```

### Hash#merge

<pre class="fmrb-sig"><code>merge(Hash other) -&gt; self</code></pre>

他のハッシュと合わせた新しいハッシュを返す

**同じキーは相手の値になる**。設定の上書きに使う。
```ruby
conf = defaults.merge(user)
```

### Hash#merge!

<pre class="fmrb-sig"><code>merge!(
  Hash other,
  *Hash others
) ?{ (untyped key, untyped old, untyped new) -&gt; untyped } -&gt; self</code></pre>

自分に他のハッシュを取り込む

**自分に混ぜる**。いくつでも渡せる。ブロックがあれば、同じキーの値は
`{ |key, old, new| ... }` の値になる。**引数なしは ArgumentError** (CRuby は自分を返す)。
```ruby
conf.merge!(user)
sum.merge!(add) { |k, a, b| a + b }
```

### Hash#rassoc

<pre class="fmrb-sig"><code>rassoc(untyped value) -&gt; (<a href="../Array/">Array</a>[untyped] | nil)</code></pre>

値がそれの [キー, 値] を返す

```ruby
{a: 1}.rassoc(1)  #=> [:a, 1]
```

### Hash#rehash

<pre class="fmrb-sig"><code>rehash() -&gt; self</code></pre>

キーの並びを作り直す

キーにした配列などを後から書き換えたときに呼ぶ。
```ruby
h.rehash
```

### Hash#reject

<pre class="fmrb-sig"><code>reject() { (untyped key, untyped value) -&gt; untyped } -&gt; Hash[untyped, untyped]</code></pre>

ブロックが偽の組だけのハッシュを返す

```ruby
h.reject { |k, v| v.nil? }
```

### Hash#reject!

<pre class="fmrb-sig"><code>reject!() { (untyped key, untyped value) -&gt; untyped } -&gt; (Hash[untyped, untyped] | nil)</code></pre>

ブロックが真の組を除く (書き換える)

```ruby
h.reject! { |k, v| v == 0 }
```

### Hash#replace

<pre class="fmrb-sig"><code>replace(Hash[untyped, untyped] other) -&gt; self</code></pre>

中身を別のハッシュと入れ替える

```ruby
h.replace({a: 1})
```

### Hash#select

<pre class="fmrb-sig"><code>select() { (untyped key, untyped value) -&gt; untyped } -&gt; Hash[untyped, untyped]</code></pre>

ブロックが真の組だけのハッシュを返す

**ハッシュが返る** (配列でなく)。
```ruby
h.select { |k, v| v > 1 }
```

### Hash#select!

<pre class="fmrb-sig"><code>select!() { (untyped key, untyped value) -&gt; untyped } -&gt; (Hash[untyped, untyped] | nil)</code></pre>

ブロックが真の組だけ残す (書き換える)

```ruby
h.select! { |k, v| v > 1 }
```

### Hash#shift

<pre class="fmrb-sig"><code>shift() -&gt; (<a href="../Array/">Array</a>[untyped] | nil)</code></pre>

最初の組を取り出して除く

```ruby
k, v = h.shift
```

### Hash#size

<pre class="fmrb-sig"><code>size() -&gt; <a href="../Integer/">Integer</a></code></pre>

組の数を返す (length と同じ)

```ruby
h.size
```

### Hash#store

<pre class="fmrb-sig"><code>store(untyped key, untyped value) -&gt; untyped</code></pre>

キーに値を入れる ([]= と同じ)

```ruby
h.store(:a, 1)
```

### Hash#to_h

<pre class="fmrb-sig"><code>to_h() ?{ (untyped key, untyped value) -&gt; <a href="../Array/">Array</a>[untyped] } -&gt; Hash[untyped, untyped]</code></pre>

ハッシュとして返す

ブロックなしは自分自身。ブロックは [キー, 値] の組を返し、それで作った新しいハッシュになる。
```ruby
h.to_h
inv = h.to_h { |k, v| [v, k] }
```

### Hash#value?

<pre class="fmrb-sig"><code>value?(untyped value) -&gt; bool</code></pre>

その値があるか

```ruby
h.value?(1)
```

### Hash#values

<pre class="fmrb-sig"><code>values() -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

値を全部配列で返す

```ruby
h.values.each { |v| p v }
```

### Hash#dig

<pre class="fmrb-sig"><code>dig(untyped key, *untyped keys) -&gt; untyped</code></pre>

入れ子のハッシュや配列をたどる

途中が nil なら nil を返す。
```ruby
conf.dig(:screen, :width)
```

### Hash#fetch

<pre class="fmrb-sig"><code>fetch(
  untyped key,
  ?untyped default
) ?{ (untyped key) -&gt; untyped } -&gt; untyped</code></pre>

キーの値を返す (無いときを決められる)

**無いキーは KeyError**。既定値かブロックを渡すと、無いときはそれが返る。
```ruby
w = conf.fetch(:width, 320)
```

### Hash#slice

<pre class="fmrb-sig"><code>slice(*untyped keys) -&gt; Hash[untyped, untyped]</code></pre>

指定したキーだけのハッシュ

```ruby
h.slice(:a, :b)
```

### Hash#except

<pre class="fmrb-sig"><code>except(*untyped keys) -&gt; Hash[untyped, untyped]</code></pre>

指定したキーを除いたハッシュ

```ruby
h.except(:secret)
```

### Hash#transform_values

<pre class="fmrb-sig"><code>transform_values() { (untyped value) -&gt; untyped } -&gt; Hash[untyped, untyped]</code></pre>

値をブロックで変えた新しいハッシュ

```ruby
h.transform_values { |v| v * 2 }
```

### Hash#transform_keys

<pre class="fmrb-sig"><code>transform_keys() { (untyped key) -&gt; untyped } -&gt; Hash[untyped, untyped]</code></pre>

キーをブロックで変えた新しいハッシュ

```ruby
h.transform_keys { |k| k.to_s }
```

### Hash#compact

<pre class="fmrb-sig"><code>compact() -&gt; Hash[untyped, untyped]</code></pre>

値が nil の組を除いたハッシュ

```ruby
h.compact
```

### Hash#invert

<pre class="fmrb-sig"><code>invert() -&gt; Hash[untyped, untyped]</code></pre>

キーと値を入れかえたハッシュ

```ruby
{a: 1}.invert  #=> {1=>:a}
```

### Hash#update

<pre class="fmrb-sig"><code>update(
  Hash other,
  *Hash others
) ?{ (untyped key, untyped old, untyped new) -&gt; untyped } -&gt; self</code></pre>

自分に他のハッシュを取り込む (merge! と同じ)

```ruby
conf.update(user)
```

---

*このページは fmruby-core の develop@90c2bb8f の API の型定義 (`sig/`) から自動で作っています。*
