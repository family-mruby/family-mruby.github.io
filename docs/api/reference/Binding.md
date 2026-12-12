# Binding

The local variables and self of a place

Made by `binding`; pass it to `eval` to see the variables of that place.
```ruby
x = 5
b = binding
b.eval("x + 1")  #=> 6
```

## Instance methods

### Binding#eval

<pre class="fmrb-sig"><code>eval(<a href="../String/">String</a> code, ?<a href="../String/">String</a> file, ?<a href="../Integer/">Integer</a> line) -&gt; untyped</code></pre>

Run a string in that place

```ruby
b.eval("x + 1")
```

### Binding#local_variable_get

<pre class="fmrb-sig"><code>local_variable_get(<a href="../Symbol/">Symbol</a> name) -&gt; untyped</code></pre>

Read a local variable

```ruby
b.local_variable_get(:x)
```

### Binding#local_variable_set

<pre class="fmrb-sig"><code>local_variable_set(<a href="../Symbol/">Symbol</a> name, untyped value) -&gt; untyped</code></pre>

Write a local variable

```ruby
b.local_variable_set(:x, 1)
```

### Binding#local_variables

<pre class="fmrb-sig"><code>local_variables() -&gt; <a href="../Array/">Array</a>[<a href="../Symbol/">Symbol</a>]</code></pre>

The names of the local variables

```ruby
b.local_variables
```

### Binding#receiver

<pre class="fmrb-sig"><code>receiver() -&gt; untyped</code></pre>

The self of that place

```ruby
b.receiver
```

---

*Generated from the API signatures (`sig/`) of fmruby-core develop@8c8dcc7b.*
