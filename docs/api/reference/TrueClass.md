# TrueClass

The type of true

Inherits from: `Bool`

No methods are listed in this file.

## Instance methods

### TrueClass#&

<pre class="fmrb-sig"><code>&amp;(untyped other) -&gt; bool</code></pre>

Logical AND

```ruby
true & false  #=> false
```

### TrueClass#^

<pre class="fmrb-sig"><code>^(untyped other) -&gt; bool</code></pre>

Logical exclusive OR

```ruby
true ^ true  #=> false
```

### TrueClass#|

<pre class="fmrb-sig"><code>|(untyped other) -&gt; bool</code></pre>

Logical OR (always true)

```ruby
true | x  #=> true
```

---

*Generated from the API signatures (`sig/`) of fmruby-core develop@811ec0b0.*
