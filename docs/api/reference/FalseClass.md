# FalseClass

The type of false

Inherits from: `Bool`

Only `nil` and `false` are false; every other value, 0 and the empty
string included, is true. No methods are listed in this file.

## Instance methods

### FalseClass#&

<pre class="fmrb-sig"><code>&amp;(untyped other) -&gt; bool</code></pre>

Logical AND (always false)

```ruby
false & x  #=> false
```

### FalseClass#^

<pre class="fmrb-sig"><code>^(untyped other) -&gt; bool</code></pre>

Logical exclusive OR

```ruby
false ^ true  #=> true
```

### FalseClass#|

<pre class="fmrb-sig"><code>|(untyped other) -&gt; bool</code></pre>

Logical OR

```ruby
false | true  #=> true
```

---

*Generated from the API signatures (`sig/`) of fmruby-core develop@8c8dcc7b.*
