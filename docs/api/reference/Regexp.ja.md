# Regexp

正規表現

`/.../` で書く。`String` の `scan`・`match`・`match?`・`=~`・`gsub`・`sub`・`split`・
`index`・`[]` などに渡す。最初に使うときにだけ準備の時間とメモリがかかる。書けるもの: `*?` などの最短一致、`(?<name>...)`、`\1`、先読み・後読み、`[[:digit:]]`。
`\w`・`\d` は ASCII だけ。`\p{Hiragana}` は使えない (`[ぁ-ん]` と書く)。端末のバージョンは、Modern は 3.7.0 から、Retro は 3.9.0 から。
```ruby
if line =~ /^(\w+)=(.*)$/
  conf[$1] = $2
end
```

## 定数

| 名前 | 型 | 中身 |
|---|---|---|
| <span class="fmrb-name">`IGNORECASE`</span> | [`Integer`](Integer.md) | 大文字と小文字を区別しない (/i) |
| <span class="fmrb-name">`EXTENDED`</span> | [`Integer`](Integer.md) | 空白とコメントを読み飛ばす (/x) |
| <span class="fmrb-name">`MULTILINE`</span> | [`Integer`](Integer.md) | . が改行にも一致する (/m) |

## クラスメソッド

### Regexp.escape

<pre class="fmrb-sig"><code>escape(<a href="../String/">String</a> text) -&gt; <a href="../String/">String</a></code></pre>

特別な文字に \ を付けた文字列を返す

```ruby
Regexp.escape("a.b*c")  #=> "a\\.b\\*c"
```

### Regexp.union

<pre class="fmrb-sig"><code>union(*untyped patterns) -&gt; Regexp</code></pre>

どれかに一致する正規表現を作る

文字列は `escape` してから使う。配列 1 つでもよい。
```ruby
Regexp.union("a.b", /c/)
Regexp.union(["cat", "dog"])
```

### Regexp.last_match

<pre class="fmrb-sig"><code>last_match(?<a href="../Integer/">Integer</a> | <a href="../String/">String</a> | <a href="../Symbol/">Symbol</a> group) -&gt; untyped</code></pre>

最後の一致を返す

`$~` と同じ。番号を渡すとその組の文字列 (`$1` は `last_match(1)`)。最後に一致しなかったときは nil。
```ruby
s.gsub(/<(\w+)>/) { Regexp.last_match(1) }
```

## インスタンスメソッド

### Regexp#initialize

<pre class="fmrb-sig"><code>initialize(<a href="../String/">String</a> | Regexp pattern, ?untyped options) -&gt; void</code></pre>

文字列から正規表現を作る

書き方が正しくなければ `RegexpError`。文字列をそのまま探すときは
`Regexp.escape` を通す。
```ruby
re = Regexp.new("^" + Regexp.escape(word))
re = Regexp.new("abc", Regexp::IGNORECASE)
```

### Regexp#match

<pre class="fmrb-sig"><code>match(<a href="../String/">String</a> | nil text, ?<a href="../Integer/">Integer</a> position) -&gt; (<a href="../MatchData/">MatchData</a> | nil)</code></pre>

一致した所を返す

一致しなければ **nil**。2 つめで探し始める文字の位置を指せる。
```ruby
m = /(\d+)/.match("ab12")
n = m[1].to_i if m
```

### Regexp#match?

<pre class="fmrb-sig"><code>match?(<a href="../String/">String</a> | nil text, ?<a href="../Integer/">Integer</a> position) -&gt; bool</code></pre>

一致するか

`$~` を変えない。
```ruby
if /\.rb\z/.match?(name)
```

### Regexp#=~

<pre class="fmrb-sig"><code>=~(<a href="../String/">String</a> | nil text) -&gt; (<a href="../Integer/">Integer</a> | nil)</code></pre>

一致した位置を返す

文字の位置。一致しなければ **nil**。
```ruby
/b/ =~ "abc"  #=> 1
```

### Regexp#===

<pre class="fmrb-sig"><code>===(untyped text) -&gt; bool</code></pre>

一致するか (case の when 用)

```ruby
case name
when /\.rb\z/ then :ruby
end
```

### Regexp#source

<pre class="fmrb-sig"><code>source() -&gt; <a href="../String/">String</a></code></pre>

パターンの文字列を返す

```ruby
/a+/i.source  #=> "a+"
```

### Regexp#options

<pre class="fmrb-sig"><code>options() -&gt; <a href="../Integer/">Integer</a></code></pre>

オプションの値を返す

```ruby
/a/i.options  #=> 1
```

### Regexp#casefold?

<pre class="fmrb-sig"><code>casefold?() -&gt; bool</code></pre>

大文字と小文字を区別しないか

```ruby
/a/i.casefold?  #=> true
```

### Regexp#names

<pre class="fmrb-sig"><code>names() -&gt; <a href="../Array/">Array</a>[<a href="../String/">String</a>]</code></pre>

組の名前を返す

```ruby
/(?<y>\d+)-(?<m>\d+)/.names
#=> ["y", "m"]
```

### Regexp#named_captures

<pre class="fmrb-sig"><code>named_captures() -&gt; <a href="../Hash/">Hash</a>[<a href="../String/">String</a>, untyped]</code></pre>

組の名前と番号を返す

```ruby
/(?<y>\d+)/.named_captures
#=> {"y" => [1]}
```

### Regexp#to_s

<pre class="fmrb-sig"><code>to_s() -&gt; <a href="../String/">String</a></code></pre>

パターンを (?i-mx:...) の形で返す

```ruby
/a/i.to_s  #=> "(?i-mx:a)"
```

### Regexp#==

<pre class="fmrb-sig"><code>==(untyped other) -&gt; bool</code></pre>

パターンとオプションが同じか

```ruby
/a/ == /a/  #=> true
```

---

*このページは fmruby-core の develop@90c2bb8f の API の型定義 (`sig/`) から自動で作っています。*
