# MatchData

正規表現が一致した結果

`String#match`・`Regexp#match`・`$~` が返す。
```ruby
m = "2026-12".match(/(?<y>\d+)-(\d+)/)
m[0]    #=> "2026-12"
m[:y]   #=> "2026"
```

## インスタンスメソッド

### MatchData#[]

<pre class="fmrb-sig"><code>[](untyped group, ?<a href="../Integer/">Integer</a> length) -&gt; untyped</code></pre>

一致した文字列や組を返す

0 は全体、1 からは組、名前でも指せる。無い番号と、一致しなかった組は nil。無い名前は IndexError。
```ruby
m[0]
m[1]
m[:year]
```

### MatchData#captures

<pre class="fmrb-sig"><code>captures() -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

組の文字列を配列で返す

```ruby
"k=12".match(/(\w)=(\d+)/).captures
#=> ["k", "12"]
```

### MatchData#named_captures

<pre class="fmrb-sig"><code>named_captures() -&gt; <a href="../Hash/">Hash</a>[<a href="../String/">String</a>, untyped]</code></pre>

名前の付いた組をハッシュで返す

```ruby
"a1".match(/(?<n>\d)/).named_captures
#=> {"n" => "1"}
```

### MatchData#names

<pre class="fmrb-sig"><code>names() -&gt; <a href="../Array/">Array</a>[<a href="../String/">String</a>]</code></pre>

組の名前を返す

```ruby
m.names  #=> ["y"]
```

### MatchData#to_a

<pre class="fmrb-sig"><code>to_a() -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

全体と組を配列で返す

```ruby
all, key, value = m.to_a
```

### MatchData#values_at

<pre class="fmrb-sig"><code>values_at(*<a href="../Integer/">Integer</a> groups) -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

番号で選んだ組を返す

```ruby
m.values_at(1, 3)
```

### MatchData#length

<pre class="fmrb-sig"><code>length() -&gt; <a href="../Integer/">Integer</a></code></pre>

全体と組の数を返す

```ruby
m.length
```

### MatchData#size

<pre class="fmrb-sig"><code>size() -&gt; <a href="../Integer/">Integer</a></code></pre>

全体と組の数を返す

```ruby
m.size
```

### MatchData#begin

<pre class="fmrb-sig"><code>begin(<a href="../Integer/">Integer</a> | <a href="../String/">String</a> | <a href="../Symbol/">Symbol</a> group) -&gt; (<a href="../Integer/">Integer</a> | nil)</code></pre>

始まりの位置を返す

文字の位置。引数は組の番号か名前 (0 は全体)。
```ruby
m.begin(0)
```

### MatchData#end

<pre class="fmrb-sig"><code>end(<a href="../Integer/">Integer</a> | <a href="../String/">String</a> | <a href="../Symbol/">Symbol</a> group) -&gt; (<a href="../Integer/">Integer</a> | nil)</code></pre>

終わりの次の位置を返す

```ruby
rest = s[m.end(0)..-1]
```

### MatchData#offset

<pre class="fmrb-sig"><code>offset(<a href="../Integer/">Integer</a> | <a href="../String/">String</a> | <a href="../Symbol/">Symbol</a> group) -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

始まりと終わりの位置を返す

```ruby
from, to = m.offset(0)
```

### MatchData#pre_match

<pre class="fmrb-sig"><code>pre_match() -&gt; <a href="../String/">String</a></code></pre>

一致した所より前を返す

```ruby
"abc".match(/b/).pre_match  #=> "a"
```

### MatchData#post_match

<pre class="fmrb-sig"><code>post_match() -&gt; <a href="../String/">String</a></code></pre>

一致した所より後ろを返す

```ruby
"abc".match(/b/).post_match  #=> "c"
```

### MatchData#string

<pre class="fmrb-sig"><code>string() -&gt; <a href="../String/">String</a></code></pre>

探した元の文字列を返す

```ruby
m.string
```

### MatchData#regexp

<pre class="fmrb-sig"><code>regexp() -&gt; <a href="../Regexp/">Regexp</a></code></pre>

使った正規表現を返す

```ruby
m.regexp
```

### MatchData#to_s

<pre class="fmrb-sig"><code>to_s() -&gt; <a href="../String/">String</a></code></pre>

一致した文字列を返す

```ruby
m.to_s  # m[0] と同じ
```

---

*このページは fmruby-core の develop@90c2bb8f の API の型定義 (`sig/`) から自動で作っています。*
