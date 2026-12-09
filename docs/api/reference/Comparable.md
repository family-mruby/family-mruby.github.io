# Comparable

Helpers for anything that can be compared

`include Comparable` in a class that defines `<=>` gives it `<`, `between?`,
`clamp` and the rest. Numbers (`Integer`, `Float`) and `String` have them already.

## Instance methods

### Comparable#clamp

<pre class="fmrb-sig"><code>clamp(untyped min, ?untyped max) -&gt; untyped</code></pre>

Keep it inside a range

Takes the two ends, or a range.
```ruby
x = x.clamp(0, 319)
v = v.clamp(0..100)
```

### Comparable#between?

<pre class="fmrb-sig"><code>between?(untyped min, untyped max) -&gt; bool</code></pre>

Whether it is between min and max (inclusive)

```ruby
ok = v.between?(1, 9)
```

---

*Generated from the API signatures (`sig/`) of fmruby-core develop@811ec0b0.*
