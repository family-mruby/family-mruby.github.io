# Float

小数 (浮動小数点数)

`Integer` との四則・比較ができる。**小数どうしを `==` で比べない** (差の大きさで比べる)。
0.0 で割っても落ちず Infinity になる。`to_i` は切り捨てで、`round` は四捨五入。

## インスタンスメソッド

### Float#%

<pre class="fmrb-sig"><code>%(<a href="../Integer/">Integer</a> | Float other) -&gt; Float</code></pre>

割ったあまりを求める

```ruby
5.5 % 2.0  #=> 1.5
```

### Float#*

<pre class="fmrb-sig"><code>*(<a href="../Integer/">Integer</a> | Float other) -&gt; Float</code></pre>

かけ算をする

```ruby
x * 0.5
```

### Float#**

<pre class="fmrb-sig"><code>**(<a href="../Integer/">Integer</a> | Float other) -&gt; Float</code></pre>

べき乗を求める

```ruby
2.0 ** 0.5
```

### Float#+

<pre class="fmrb-sig"><code>+(<a href="../Integer/">Integer</a> | Float other) -&gt; Float</code></pre>

足し算をする

```ruby
x + 1.0
```

### Float#+@

<pre class="fmrb-sig"><code>+@() -&gt; Float</code></pre>

自分自身を返す (単項プラス)

```ruby
+x
```

### Float#-

<pre class="fmrb-sig"><code>-(<a href="../Integer/">Integer</a> | Float other) -&gt; Float</code></pre>

引き算をする

```ruby
x - 1.0
```

### Float#-@

<pre class="fmrb-sig"><code>-@() -&gt; Float</code></pre>

符号を反転する (単項マイナス)

```ruby
-x
```

### Float#/

<pre class="fmrb-sig"><code>/(<a href="../Integer/">Integer</a> | Float other) -&gt; Float</code></pre>

割り算をする

**0.0 で割っても落ちない** (Infinity になる)。
```ruby
x / 2.0
```

### Float#<

<pre class="fmrb-sig"><code>&lt;(<a href="../Integer/">Integer</a> | Float other) -&gt; bool</code></pre>

より小さいかどうか

```ruby
if x < 1.0
```

### Float#<=

<pre class="fmrb-sig"><code>&lt;=(<a href="../Integer/">Integer</a> | Float other) -&gt; bool</code></pre>

以下かどうか

```ruby
if x <= 1.0
```

### Float#<=>

<pre class="fmrb-sig"><code>&lt;=&gt;(<a href="../Integer/">Integer</a> | Float other) -&gt; (<a href="../Integer/">Integer</a> | nil)</code></pre>

大小を比べて -1 / 0 / 1 を返す

```ruby
a <=> b
```

### Float#==

<pre class="fmrb-sig"><code>==(untyped other) -&gt; bool</code></pre>

等しいかどうか

**小数どうしを == で比べない**。計算のたびに端が狂うので、差の大きさで比べる。
```ruby
(a - b).abs < 0.001
```

### Float#===

<pre class="fmrb-sig"><code>===(untyped other) -&gt; bool</code></pre>

case での等しさを判定する

```ruby
case x
when 1.0 then hit
end
```

### Float#>

<pre class="fmrb-sig"><code>&gt;(<a href="../Integer/">Integer</a> | Float other) -&gt; bool</code></pre>

より大きいかどうか

```ruby
if x > 0.0
```

### Float#>=

<pre class="fmrb-sig"><code>&gt;=(<a href="../Integer/">Integer</a> | Float other) -&gt; bool</code></pre>

以上かどうか

```ruby
if x >= 0.0
```

### Float#abs

<pre class="fmrb-sig"><code>abs() -&gt; Float</code></pre>

絶対値を返す

```ruby
d = (a - b).abs
```

### Float#between?

<pre class="fmrb-sig"><code>between?(<a href="../Integer/">Integer</a> | Float min, <a href="../Integer/">Integer</a> | Float max) -&gt; bool</code></pre>

2 つの値の間にあるか

```ruby
v.between?(0.0, 1.0)
```

### Float#ceil

<pre class="fmrb-sig"><code>ceil(?<a href="../Integer/">Integer</a> ndigits) -&gt; (<a href="../Integer/">Integer</a> | Float)</code></pre>

切り上げる (桁を指せる)

桁を省くと Integer、桁を渡すと Float。
```ruby
3.11.ceil     #=> 4
3.11.ceil(1)  #=> 3.2
```

### Float#div

<pre class="fmrb-sig"><code>div(<a href="../Integer/">Integer</a> | Float other) -&gt; <a href="../Integer/">Integer</a></code></pre>

割り算の商 (小さい方へ丸めた整数)

```ruby
7.5.div(2)  #=> 3
```

### Float#divmod

<pre class="fmrb-sig"><code>divmod(<a href="../Integer/">Integer</a> | Float other) -&gt; <a href="../Array/">Array</a>[<a href="../Integer/">Integer</a> | Float]</code></pre>

商と余りの組を返す

```ruby
7.5.divmod(2)  #=> [3, 1.5]
```

### Float#fdiv

<pre class="fmrb-sig"><code>fdiv(<a href="../Integer/">Integer</a> | Float other) -&gt; Float</code></pre>

割り算を返す

```ruby
x.fdiv(2)
```

### Float#finite?

<pre class="fmrb-sig"><code>finite?() -&gt; bool</code></pre>

有限か

```ruby
v.finite?
```

### Float#floor

<pre class="fmrb-sig"><code>floor(?<a href="../Integer/">Integer</a> ndigits) -&gt; (<a href="../Integer/">Integer</a> | Float)</code></pre>

切り捨てる (桁を指せる)

```ruby
3.19.floor(1)  #=> 3.1
```

### Float#infinite?

<pre class="fmrb-sig"><code>infinite?() -&gt; (<a href="../Integer/">Integer</a> | nil)</code></pre>

無限か (正は 1、負は -1、でなければ nil)

```ruby
(1.0 / 0).infinite?  #=> 1
```

### Float#nan?

<pre class="fmrb-sig"><code>nan?() -&gt; bool</code></pre>

数でない値 (NaN) か

```ruby
(0.0 / 0.0).nan?  #=> true
```

### Float#quo

<pre class="fmrb-sig"><code>quo(<a href="../Integer/">Integer</a> | Float other) -&gt; Float</code></pre>

割り算を返す (fdiv と同じ)

```ruby
x.quo(2)
```

### Float#round

<pre class="fmrb-sig"><code>round(?<a href="../Integer/">Integer</a> ndigits) -&gt; (<a href="../Integer/">Integer</a> | Float)</code></pre>

四捨五入する

**ndigits を省くか 0 以下なら Integer、1 以上なら Float** を返す。ndigits が負なら
10 の位から丸める (`1234.5.round(-2)` は 1200)。**半分は 0 から遠い方へ**
(`2.5.round` は 3、`-2.5.round` は -3)。nan や無限大は FloatDomainError。
```ruby
3.14159.round(2)   #=> 3.14
2.5.round          #=> 3
```

### Float#step

<pre class="fmrb-sig"><code>step(
  <a href="../Integer/">Integer</a> | Float limit,
  ?<a href="../Integer/">Integer</a> | Float step
) { (Float x) -&gt; untyped } -&gt; self</code></pre>

上限まで刻みながらブロックを実行する

```ruby
0.0.step(1.0, 0.5) { |x| p x }
```

### Float#to_f

<pre class="fmrb-sig"><code>to_f() -&gt; Float</code></pre>

自分自身を小数として返す

そのまま返る。
```ruby
x.to_f
```

### Float#to_i

<pre class="fmrb-sig"><code>to_i() -&gt; <a href="../Integer/">Integer</a></code></pre>

小数点以下を捨てて整数にする

**切り捨て**で、四捨五入ではない。負の数は 0 に近づく。
```ruby
1.9.to_i   #=> 1
(-1.9).to_i #=> -1
```

### Float#to_s

<pre class="fmrb-sig"><code>to_s() -&gt; <a href="../String/">String</a></code></pre>

文字列に変える

```ruby
x.to_s
```

### Float#truncate

<pre class="fmrb-sig"><code>truncate(?<a href="../Integer/">Integer</a> ndigits) -&gt; (<a href="../Integer/">Integer</a> | Float)</code></pre>

0 の方へ切り捨てる

```ruby
-2.7.truncate  #=> -2
```

### Float#clamp

<pre class="fmrb-sig"><code>clamp(
  <a href="../Integer/">Integer</a> | Float | <a href="../Range/">Range</a> min,
  ?<a href="../Integer/">Integer</a> | Float max
) -&gt; (<a href="../Integer/">Integer</a> | Float)</code></pre>

範囲の中に収める

2 つの端か、範囲を渡す。
```ruby
a = a.clamp(0.0, 1.0)
```

### Float#positive?

<pre class="fmrb-sig"><code>positive?() -&gt; bool</code></pre>

0 より大きいか

```ruby
vx.positive?
```

### Float#negative?

<pre class="fmrb-sig"><code>negative?() -&gt; bool</code></pre>

0 より小さいか

```ruby
vx.negative?
```

---

*このページは fmruby-core の develop@811ec0b0 の API の型定義 (`sig/`) から自動で作っています。*
