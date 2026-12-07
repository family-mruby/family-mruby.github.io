# Class

クラス自身を表す。名前を読む

このファイルでは `name` だけを載せている (`obj.class.name`)。クラスを受け手にする
`const_defined?` と `remove_method` は `Module` に、`Object` 向けの写しは `Object` にある。

## インスタンスメソッド

### Class#name

<pre class="fmrb-sig"><code>name() -&gt; <a href="../String/">String</a></code></pre>

クラス名を文字列で返す

```ruby
obj.class.name
```

### Class#new

<pre class="fmrb-sig"><code>new(*untyped arguments) -&gt; untyped</code></pre>

そのクラスの物を作る

```ruby
k = Ball
b = k.new(1, 2)
```

### Class#superclass

<pre class="fmrb-sig"><code>superclass() -&gt; (Class | nil)</code></pre>

親クラスを返す

```ruby
Integer.superclass  #=> Numeric
```

---

*このページは fmruby-core の develop@5d436252 の API の型定義 (`sig/`) から自動で作っています。*
