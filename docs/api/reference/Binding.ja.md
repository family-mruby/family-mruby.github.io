# Binding

その場の局所変数と self をまとめたもの

`binding` で作り、`eval` に渡すとその場の変数が見える。
```ruby
x = 5
b = binding
b.eval("x + 1")  #=> 6
```

## インスタンスメソッド

### Binding#eval

<pre class="fmrb-sig"><code>eval(<a href="../String/">String</a> code, ?<a href="../String/">String</a> file, ?<a href="../Integer/">Integer</a> line) -&gt; untyped</code></pre>

その場で文字列を実行する

```ruby
b.eval("x + 1")
```

### Binding#local_variable_get

<pre class="fmrb-sig"><code>local_variable_get(<a href="../Symbol/">Symbol</a> name) -&gt; untyped</code></pre>

局所変数を読む

```ruby
b.local_variable_get(:x)
```

### Binding#local_variable_set

<pre class="fmrb-sig"><code>local_variable_set(<a href="../Symbol/">Symbol</a> name, untyped value) -&gt; untyped</code></pre>

局所変数に書く

```ruby
b.local_variable_set(:x, 1)
```

### Binding#local_variables

<pre class="fmrb-sig"><code>local_variables() -&gt; <a href="../Array/">Array</a>[<a href="../Symbol/">Symbol</a>]</code></pre>

局所変数の名前の配列

```ruby
b.local_variables
```

### Binding#receiver

<pre class="fmrb-sig"><code>receiver() -&gt; untyped</code></pre>

その場の self

```ruby
b.receiver
```

---

*このページは fmruby-core の develop@8c8dcc7b の API の型定義 (`sig/`) から自動で作っています。*
