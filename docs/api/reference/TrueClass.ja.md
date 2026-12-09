# TrueClass

真を表す true の型

継承元: `Bool`

このファイルにはメソッドを載せていない。

## インスタンスメソッド

### TrueClass#&

<pre class="fmrb-sig"><code>&amp;(untyped other) -&gt; bool</code></pre>

論理積

```ruby
true & false  #=> false
```

### TrueClass#^

<pre class="fmrb-sig"><code>^(untyped other) -&gt; bool</code></pre>

排他的論理和

```ruby
true ^ true  #=> false
```

### TrueClass#|

<pre class="fmrb-sig"><code>|(untyped other) -&gt; bool</code></pre>

論理和 (いつも true)

```ruby
true | x  #=> true
```

---

*このページは fmruby-core の develop@811ec0b0 の API の型定義 (`sig/`) から自動で作っています。*
