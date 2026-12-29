# MatchData

The result of a match

What `String#match`, `Regexp#match` and `$~` return.
```ruby
m = "2026-12".match(/(?<y>\d+)-(\d+)/)
m[0]    #=> "2026-12"
m[:y]   #=> "2026"
```

## Instance methods

### MatchData#[]

<pre class="fmrb-sig"><code>[](untyped group, ?<a href="../Integer/">Integer</a> length) -&gt; untyped</code></pre>

Return the matched text or a group

0 is the whole match, 1 and up the groups; a name works too. nil for a number
that does not exist and for a group that did not match, IndexError for an unknown
name.
```ruby
m[0]
m[1]
m[:year]
```

### MatchData#captures

<pre class="fmrb-sig"><code>captures() -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

Return the groups as an array

```ruby
"k=12".match(/(\w)=(\d+)/).captures
#=> ["k", "12"]
```

### MatchData#named_captures

<pre class="fmrb-sig"><code>named_captures() -&gt; <a href="../Hash/">Hash</a>[<a href="../String/">String</a>, untyped]</code></pre>

Return the named groups as a hash

```ruby
"a1".match(/(?<n>\d)/).named_captures
#=> {"n" => "1"}
```

### MatchData#names

<pre class="fmrb-sig"><code>names() -&gt; <a href="../Array/">Array</a>[<a href="../String/">String</a>]</code></pre>

Return the names of the groups

```ruby
m.names  #=> ["y"]
```

### MatchData#to_a

<pre class="fmrb-sig"><code>to_a() -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

Return the match and its groups as an array

```ruby
all, key, value = m.to_a
```

### MatchData#values_at

<pre class="fmrb-sig"><code>values_at(*<a href="../Integer/">Integer</a> groups) -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

Return the groups with these numbers

```ruby
m.values_at(1, 3)
```

### MatchData#length

<pre class="fmrb-sig"><code>length() -&gt; <a href="../Integer/">Integer</a></code></pre>

Return the number of groups, the match included

```ruby
m.length
```

### MatchData#size

<pre class="fmrb-sig"><code>size() -&gt; <a href="../Integer/">Integer</a></code></pre>

Return the number of groups, the match included

```ruby
m.size
```

### MatchData#begin

<pre class="fmrb-sig"><code>begin(<a href="../Integer/">Integer</a> | <a href="../String/">String</a> | <a href="../Symbol/">Symbol</a> group) -&gt; (<a href="../Integer/">Integer</a> | nil)</code></pre>

Return where it begins

The character position. The argument is a group's number or name (0 is the whole).
```ruby
m.begin(0)
```

### MatchData#end

<pre class="fmrb-sig"><code>end(<a href="../Integer/">Integer</a> | <a href="../String/">String</a> | <a href="../Symbol/">Symbol</a> group) -&gt; (<a href="../Integer/">Integer</a> | nil)</code></pre>

Return the position after its end

```ruby
rest = s[m.end(0)..-1]
```

### MatchData#offset

<pre class="fmrb-sig"><code>offset(<a href="../Integer/">Integer</a> | <a href="../String/">String</a> | <a href="../Symbol/">Symbol</a> group) -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

Return where it begins and ends

```ruby
from, to = m.offset(0)
```

### MatchData#pre_match

<pre class="fmrb-sig"><code>pre_match() -&gt; <a href="../String/">String</a></code></pre>

Return the text before the match

```ruby
"abc".match(/b/).pre_match  #=> "a"
```

### MatchData#post_match

<pre class="fmrb-sig"><code>post_match() -&gt; <a href="../String/">String</a></code></pre>

Return the text after the match

```ruby
"abc".match(/b/).post_match  #=> "c"
```

### MatchData#string

<pre class="fmrb-sig"><code>string() -&gt; <a href="../String/">String</a></code></pre>

Return the text that was searched

```ruby
m.string
```

### MatchData#regexp

<pre class="fmrb-sig"><code>regexp() -&gt; <a href="../Regexp/">Regexp</a></code></pre>

Return the pattern that was used

```ruby
m.regexp
```

### MatchData#to_s

<pre class="fmrb-sig"><code>to_s() -&gt; <a href="../String/">String</a></code></pre>

Return the matched text

```ruby
m.to_s  # m[0] と同じ
```

---

*Generated from the API signatures (`sig/`) of fmruby-core develop@90c2bb8f.*
