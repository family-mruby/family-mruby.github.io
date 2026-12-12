# Fiber

途中で止めて後で続きから動かせる処理

`resume` で動かし、中の `Fiber.yield` で止まる (値を外へ返す)。次の `resume` は止まった所から続く。アプリの本体は Task なので、これは **Task の中の Fiber** として動く。`Enumerator#next` も中で Fiber を使う (doc/reference/mruby_task_fiber.md)。
```ruby
f = Fiber.new do
  Fiber.yield 1
  2
end
f.resume  #=> 1
f.resume  #=> 2
f.alive?  #=> false
```

## クラスメソッド

### Fiber.new

<pre class="fmrb-sig"><code>new() { (*untyped arguments) -&gt; untyped } -&gt; Fiber</code></pre>

ブロックを Fiber にする (まだ動かない)

```ruby
f = Fiber.new { |x| Fiber.yield x * 2 }
```

### Fiber.yield

<pre class="fmrb-sig"><code>yield(*untyped values) -&gt; untyped</code></pre>

止まって resume した側へ値を返す

```ruby
Fiber.yield frame
```

### Fiber.current

<pre class="fmrb-sig"><code>current() -&gt; Fiber</code></pre>

今動いている Fiber

```ruby
me = Fiber.current
```

## インスタンスメソッド

### Fiber#resume

<pre class="fmrb-sig"><code>resume(*untyped arguments) -&gt; untyped</code></pre>

動かす (止まった所から続ける)

最初の resume の引数はブロックの引数、2 回目からは `Fiber.yield` の値になる。終わった Fiber を resume すると FiberError。
```ruby
v = f.resume(3)
```

### Fiber#alive?

<pre class="fmrb-sig"><code>alive?() -&gt; bool</code></pre>

まだ終わっていないか

```ruby
f.resume while f.alive?
```

### Fiber#transfer

<pre class="fmrb-sig"><code>transfer(*untyped arguments) -&gt; untyped</code></pre>

この Fiber へ制御を移す (戻る先なし)

`resume` と違い、終わっても呼んだ側へは戻らない。戻るなら相手から `transfer` し直す。
transfer で入った Fiber の中では `Task.pass`・`sleep` が使えない (RuntimeError、または VM 全体が止まる)。ふつうは `resume` を使う。
```ruby
main = Fiber.current
f = Fiber.new { main.transfer(:back) }
f.transfer  #=> :back
```

---

*このページは fmruby-core の develop@8c8dcc7b の API の型定義 (`sig/`) から自動で作っています。*
