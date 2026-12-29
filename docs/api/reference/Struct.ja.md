# Struct

名前つきのフィールドを持つクラスを作る

`Struct.new(:x, :y)` が新しいクラスを返す。フィールドは読み書きできる (読み取り専用なら `Data`)。ブロックを渡すとメソッドを足せる。
```ruby
Point = Struct.new(:x, :y)
pt = Point.new(1, 2)
pt.x += 1
pt.to_a  #=> [2, 2]
```

## クラスメソッド

### Struct.new

<pre class="fmrb-sig"><code>new(*<a href="../Symbol/">Symbol</a> fields, ?keyword_init: bool) ?{ () -&gt; untyped } -&gt; <a href="../Class/">Class</a></code></pre>

フィールドの名前からクラスを作る

`keyword_init: true` で `new(x: 1, y: 2)` の形にする。
```ruby
Point = Struct.new(:x, :y)
Cfg = Struct.new(:w, :h,
  keyword_init: true)
```

## インスタンスメソッド

### Struct#members

<pre class="fmrb-sig"><code>members() -&gt; <a href="../Array/">Array</a>[<a href="../Symbol/">Symbol</a>]</code></pre>

フィールドの名前の配列

```ruby
pt.members  #=> [:x, :y]
```

### Struct#to_a

<pre class="fmrb-sig"><code>to_a() -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

フィールドの値の配列

```ruby
x, y = pt.to_a
```

### Struct#values

<pre class="fmrb-sig"><code>values() -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

フィールドの値の配列 (to_a と同じ)

```ruby
pt.values
```

### Struct#to_h

<pre class="fmrb-sig"><code>to_h() ?{ (<a href="../Symbol/">Symbol</a> name, untyped value) -&gt; <a href="../Array/">Array</a>[untyped] } -&gt; <a href="../Hash/">Hash</a>[<a href="../Symbol/">Symbol</a>, untyped]</code></pre>

フィールドの名前と値のハッシュ

```ruby
pt.to_h  #=> {x: 1, y: 2}
```

### Struct#[]

<pre class="fmrb-sig"><code>[](<a href="../Symbol/">Symbol</a> | <a href="../String/">String</a> | <a href="../Integer/">Integer</a> field) -&gt; untyped</code></pre>

名前か位置でフィールドを読む

```ruby
pt[:x]
pt[0]
```

### Struct#[]=

<pre class="fmrb-sig"><code>[]=(<a href="../Symbol/">Symbol</a> | <a href="../String/">String</a> | <a href="../Integer/">Integer</a> field, untyped value) -&gt; untyped</code></pre>

名前か位置でフィールドに書く

```ruby
pt[:x] = 5
```

### Struct#each

<pre class="fmrb-sig"><code>each() { (untyped value) -&gt; untyped } -&gt; self</code></pre>

フィールドの値を順に渡す

```ruby
pt.each { |v| p v }
```

### Struct#size

<pre class="fmrb-sig"><code>size() -&gt; <a href="../Integer/">Integer</a></code></pre>

フィールドの数

```ruby
pt.size  #=> 2
```

### Struct#==

<pre class="fmrb-sig"><code>==(untyped other) -&gt; bool</code></pre>

全部のフィールドが == か

```ruby
Point.new(1, 2) == Point.new(1, 2)
```

---

*このページは fmruby-core の develop@90c2bb8f の API の型定義 (`sig/`) から自動で作っています。*
