# FalseClass

偽を表す false の型

継承元: `Bool`

`nil` と `false` だけが偽で、ほかの値 (0 や空文字列も) は真。このファイルにはメソッドを載せていない。

## インスタンスメソッド

### FalseClass#&

<pre class="fmrb-sig"><code>&amp;(untyped other) -&gt; bool</code></pre>

論理積 (いつも false)

```ruby
false & x  #=> false
```

### FalseClass#^

<pre class="fmrb-sig"><code>^(untyped other) -&gt; bool</code></pre>

排他的論理和

```ruby
false ^ true  #=> true
```

### FalseClass#|

<pre class="fmrb-sig"><code>|(untyped other) -&gt; bool</code></pre>

論理和

```ruby
false | true  #=> true
```

---

*このページは fmruby-core の develop@811ec0b0 の API の型定義 (`sig/`) から自動で作っています。*
