# Proc

A block held as a value

Normally made with `proc` or `->` and run with `call` (or `.()`). Under
Spinel it **cannot capture an outer local**, so pass what a stored Proc
needs as arguments.

## Class methods

### Proc.new

<pre class="fmrb-sig"><code>new() { (untyped argument) -&gt; untyped } -&gt; Proc</code></pre>

Make a Proc

Normally made with `proc` or `->`.
```ruby
f = Proc.new { |v| v * 2 }
```

## Instance methods

### Proc#[]

<pre class="fmrb-sig"><code>[](*untyped arguments) -&gt; untyped</code></pre>

Call it (same as call)

```ruby
f = lambda { |x| x * 2 }
f[3]  #=> 6
```

### Proc#arity

<pre class="fmrb-sig"><code>arity() -&gt; <a href="../Integer/">Integer</a></code></pre>

Return the number of parameters

Negative when some are optional.
```ruby
lambda { |a, b| }.arity  #=> 2
```

### Proc#call

<pre class="fmrb-sig"><code>call(*untyped arguments) -&gt; untyped</code></pre>

Call Proc

Can also be written `.()`.
```ruby
f.call(3)
```

---

*Generated from the API signatures (`sig/`) of fmruby-core develop@5d436252.*
