# Proc

ブロックを値にしたもの

ふつうは `proc` か `->` で作り、`call` (または `.()`) で呼ぶ。Spinel では
**外のローカル変数を掴めない**ので、後で呼ぶ Proc に渡す値は引数で渡す。

## クラスメソッド

### Proc.new

<pre class="fmrb-sig"><code>new() { (untyped argument) -&gt; untyped } -&gt; Proc</code></pre>

手続きを作る

普通は `proc` か `->` で作る。
```ruby
f = Proc.new { |v| v * 2 }
```

## インスタンスメソッド

### Proc#[]

<pre class="fmrb-sig"><code>[](*untyped arguments) -&gt; untyped</code></pre>

呼び出す (call と同じ)

```ruby
f = lambda { |x| x * 2 }
f[3]  #=> 6
```

### Proc#arity

<pre class="fmrb-sig"><code>arity() -&gt; <a href="../Integer/">Integer</a></code></pre>

受け取る引数の数を返す

省略できる引数があると負の数。
```ruby
lambda { |a, b| }.arity  #=> 2
```

### Proc#call

<pre class="fmrb-sig"><code>call(*untyped arguments) -&gt; untyped</code></pre>

Proc を呼び出す

`.()` とも書ける。
```ruby
f.call(3)
```

---

*このページは fmruby-core の develop@811ec0b0 の API の型定義 (`sig/`) から自動で作っています。*
