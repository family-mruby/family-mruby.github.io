# Random

種を与えられる乱数の並び

`Random.new(seed)` で種を固定すると、同じ並びを作り直せる (ゲームの面の再現・試験)。並びは端末の語の幅で違う (ESP32・ブラウザ版の 32 ビットと sim・ネイティブ版の 64 ビット)。
`Random.new_seed` と `Random::DEFAULT` は無い。
```ruby
r = Random.new(42)
x = r.rand(10)
```

## クラスメソッド

### Random.new

<pre class="fmrb-sig"><code>new(?<a href="../Integer/">Integer</a> seed) -&gt; Random</code></pre>

乱数の並びを作る

seed を省くと、時刻などから選んだ種で始まる。
```ruby
r = Random.new(7)
```

### Random.rand

<pre class="fmrb-sig"><code>rand(?<a href="../Integer/">Integer</a> | <a href="../Float/">Float</a> | <a href="../Range/">Range</a> max) -&gt; (<a href="../Integer/">Integer</a> | <a href="../Float/">Float</a>)</code></pre>

既定の並びから乱数を引く

`Kernel#rand` と同じ並び。引数なしは 0 以上 1 未満の Float、整数なら 0 以上 max 未満の整数、範囲ならその中の数。**負の max は ArgumentError** (`Kernel#rand` は絶対値)。
```ruby
f = Random.rand
```

### Random.srand

<pre class="fmrb-sig"><code>srand(?<a href="../Integer/">Integer</a> seed) -&gt; <a href="../Integer/">Integer</a></code></pre>

既定の並びに種を与える

`Kernel#srand` と同じ。前の種を返す。
```ruby
Random.srand(42)
```

### Random.bytes

<pre class="fmrb-sig"><code>bytes(<a href="../Integer/">Integer</a> size) -&gt; <a href="../String/">String</a></code></pre>

既定の並びからバイト列を作る

size バイトのバイナリ文字列。種で決まる並びなので、鍵などには `Random.urandom` を使う。
```ruby
b = Random.bytes(4)
```

### Random.urandom

<pre class="fmrb-sig"><code>urandom(<a href="../Integer/">Integer</a> size) -&gt; <a href="../String/">String</a></code></pre>

端末の乱数のバイト列

ESP32 は esp_random() (ハードウェアの乱数)、ほかは /dev/urandom (ブラウザ版は
crypto.getRandomValues)。種に左右されない。
```ruby
key = Random.urandom(16)
```

## インスタンスメソッド

### Random#rand

<pre class="fmrb-sig"><code>rand(?<a href="../Integer/">Integer</a> | <a href="../Float/">Float</a> | <a href="../Range/">Range</a> max) -&gt; (<a href="../Integer/">Integer</a> | <a href="../Float/">Float</a>)</code></pre>

この並びから乱数を引く

引数の意味は `Random.rand` と同じ。
```ruby
r = Random.new(1)
d = r.rand(1..6)
```

### Random#srand

<pre class="fmrb-sig"><code>srand(?<a href="../Integer/">Integer</a> seed) -&gt; <a href="../Integer/">Integer</a></code></pre>

この並びに種を与え直す

前の種を返す。seed を省くと時刻などから選ぶ。
```ruby
r.srand(3)
```

### Random#bytes

<pre class="fmrb-sig"><code>bytes(<a href="../Integer/">Integer</a> size) -&gt; <a href="../String/">String</a></code></pre>

この並びからバイト列を作る

```ruby
b = r.bytes(8)
```

---

*このページは fmruby-core の develop@811ec0b0 の API の型定義 (`sig/`) から自動で作っています。*
