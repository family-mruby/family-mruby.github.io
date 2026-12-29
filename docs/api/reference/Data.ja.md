# Data

読み取り専用の値のクラスを作る

`Data.define(:x, :y)` が新しいクラスを返す。フィールドは書きかえられないので、変えるときは
`with` で新しい値を作る。`new` は位置でもキーワードでも渡せる。
```ruby
Pt = Data.define(:x, :y)
a = Pt.new(x: 1, y: 2)
b = a.with(y: 3)
a == Pt.new(1, 2)  #=> true
```

## クラスメソッド

### Data.define

<pre class="fmrb-sig"><code>define(*<a href="../Symbol/">Symbol</a> fields) ?{ () -&gt; untyped } -&gt; <a href="../Class/">Class</a></code></pre>

フィールドの名前からクラスを作る

```ruby
Pt = Data.define(:x, :y)
```

## インスタンスメソッド

### Data#with

<pre class="fmrb-sig"><code>with(**untyped fields) -&gt; self</code></pre>

一部のフィールドを変えた新しい値

```ruby
b = a.with(y: 3)
```

### Data#members

<pre class="fmrb-sig"><code>members() -&gt; <a href="../Array/">Array</a>[<a href="../Symbol/">Symbol</a>]</code></pre>

フィールドの名前の配列

```ruby
a.members  #=> [:x, :y]
```

### Data#to_h

<pre class="fmrb-sig"><code>to_h() ?{ (<a href="../Symbol/">Symbol</a> name, untyped value) -&gt; <a href="../Array/">Array</a>[untyped] } -&gt; <a href="../Hash/">Hash</a>[<a href="../Symbol/">Symbol</a>, untyped]</code></pre>

フィールドの名前と値のハッシュ

```ruby
a.to_h  #=> {x: 1, y: 2}
```

### Data#==

<pre class="fmrb-sig"><code>==(untyped other) -&gt; bool</code></pre>

全部のフィールドが == か

```ruby
a == Pt.new(x: 1, y: 2)
```

---

*このページは fmruby-core の develop@d378a1c5 の API の型定義 (`sig/`) から自動で作っています。*
