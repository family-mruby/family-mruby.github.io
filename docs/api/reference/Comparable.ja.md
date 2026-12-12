# Comparable

比べられるものに混ぜる道具

`<=>` を定義したクラスに `include Comparable` すると、`<`・`between?`・`clamp` などが使える。数 (`Integer`・`Float`) と `String` は最初から持っている。

## インスタンスメソッド

### Comparable#clamp

<pre class="fmrb-sig"><code>clamp(untyped min, ?untyped max) -&gt; untyped</code></pre>

範囲の中に収める

2 つの端か、範囲を渡す。
```ruby
x = x.clamp(0, 319)
v = v.clamp(0..100)
```

### Comparable#between?

<pre class="fmrb-sig"><code>between?(untyped min, untyped max) -&gt; bool</code></pre>

min 以上 max 以下か

```ruby
ok = v.between?(1, 9)
```

---

*このページは fmruby-core の develop@8c8dcc7b の API の型定義 (`sig/`) から自動で作っています。*
