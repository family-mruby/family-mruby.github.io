# Regexp

A regular expression

Written `/.../`. Pass it to `scan`, `match`, `match?`, `=~`, `gsub`, `sub`,
`split`, `index`, `[]` and others of `String`. The first use in an app costs some
time and memory.
Supported: lazy matches such as `*?`, `(?<name>...)`, `\1`, lookahead and
lookbehind, `[[:digit:]]`. `\w` and `\d` are ASCII only. `\p{Hiragana}` is not
supported (write `[ぁ-ん]`).
Firmware: Modern from 3.7.0, Retro from 3.9.0.
```ruby
if line =~ /^(\w+)=(.*)$/
  conf[$1] = $2
end
```

## Constants

| Name | Type | What it is |
|---|---|---|
| <span class="fmrb-name">`IGNORECASE`</span> | [`Integer`](Integer.md) | Ignore case (/i) |
| <span class="fmrb-name">`EXTENDED`</span> | [`Integer`](Integer.md) | Ignore spaces and comments (/x) |
| <span class="fmrb-name">`MULTILINE`</span> | [`Integer`](Integer.md) | . also matches a newline (/m) |

## Class methods

### Regexp.escape

<pre class="fmrb-sig"><code>escape(<a href="../String/">String</a> text) -&gt; <a href="../String/">String</a></code></pre>

Return the text with special characters escaped

```ruby
Regexp.escape("a.b*c")  #=> "a\\.b\\*c"
```

### Regexp.union

<pre class="fmrb-sig"><code>union(*untyped patterns) -&gt; Regexp</code></pre>

Make a pattern that matches any of them

Strings are escaped. One array works too.
```ruby
Regexp.union("a.b", /c/)
Regexp.union(["cat", "dog"])
```

### Regexp.last_match

<pre class="fmrb-sig"><code>last_match(?<a href="../Integer/">Integer</a> | <a href="../String/">String</a> | <a href="../Symbol/">Symbol</a> group) -&gt; untyped</code></pre>

Return the last match

The same as `$~`. With a number, the text of that group (`$1` is
`last_match(1)`). nil when the last try did not match.
```ruby
s.gsub(/<(\w+)>/) { Regexp.last_match(1) }
```

## Instance methods

### Regexp#initialize

<pre class="fmrb-sig"><code>initialize(<a href="../String/">String</a> | Regexp pattern, ?untyped options) -&gt; void</code></pre>

Make a pattern from a string

`RegexpError` when the pattern is not valid. To look for a text as it is, pass
it through `Regexp.escape`.
```ruby
re = Regexp.new("^" + Regexp.escape(word))
re = Regexp.new("abc", Regexp::IGNORECASE)
```

### Regexp#match

<pre class="fmrb-sig"><code>match(<a href="../String/">String</a> | nil text, ?<a href="../Integer/">Integer</a> position) -&gt; (<a href="../MatchData/">MatchData</a> | nil)</code></pre>

Return the match

**nil** when it does not match. The second argument is the character position
to start from.
```ruby
m = /(\d+)/.match("ab12")
n = m[1].to_i if m
```

### Regexp#match?

<pre class="fmrb-sig"><code>match?(<a href="../String/">String</a> | nil text, ?<a href="../Integer/">Integer</a> position) -&gt; bool</code></pre>

Whether it matches

It does not change `$~`.
```ruby
if /\.rb\z/.match?(name)
```

### Regexp#=~

<pre class="fmrb-sig"><code>=~(<a href="../String/">String</a> | nil text) -&gt; (<a href="../Integer/">Integer</a> | nil)</code></pre>

Return where it matches

The character position, or **nil**.
```ruby
/b/ =~ "abc"  #=> 1
```

### Regexp#===

<pre class="fmrb-sig"><code>===(untyped text) -&gt; bool</code></pre>

Whether it matches (used by case/when)

```ruby
case name
when /\.rb\z/ then :ruby
end
```

### Regexp#source

<pre class="fmrb-sig"><code>source() -&gt; <a href="../String/">String</a></code></pre>

Return the text of the pattern

```ruby
/a+/i.source  #=> "a+"
```

### Regexp#options

<pre class="fmrb-sig"><code>options() -&gt; <a href="../Integer/">Integer</a></code></pre>

Return the options as a number

```ruby
/a/i.options  #=> 1
```

### Regexp#casefold?

<pre class="fmrb-sig"><code>casefold?() -&gt; bool</code></pre>

Whether it ignores case

```ruby
/a/i.casefold?  #=> true
```

### Regexp#names

<pre class="fmrb-sig"><code>names() -&gt; <a href="../Array/">Array</a>[<a href="../String/">String</a>]</code></pre>

Return the names of the groups

```ruby
/(?<y>\d+)-(?<m>\d+)/.names
#=> ["y", "m"]
```

### Regexp#named_captures

<pre class="fmrb-sig"><code>named_captures() -&gt; <a href="../Hash/">Hash</a>[<a href="../String/">String</a>, untyped]</code></pre>

Return the names and numbers of the groups

```ruby
/(?<y>\d+)/.named_captures
#=> {"y" => [1]}
```

### Regexp#to_s

<pre class="fmrb-sig"><code>to_s() -&gt; <a href="../String/">String</a></code></pre>

Return the pattern as (?i-mx:...)

```ruby
/a/i.to_s  #=> "(?i-mx:a)"
```

### Regexp#==

<pre class="fmrb-sig"><code>==(untyped other) -&gt; bool</code></pre>

Whether the pattern and options are the same

```ruby
/a/ == /a/  #=> true
```

---

*Generated from the API signatures (`sig/`) of fmruby-core develop@90c2bb8f.*
