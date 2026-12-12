# Class

A class itself; read its name

Only `name` is listed here (`obj.class.name`). `const_defined?` and
`remove_method`, which take a class as the receiver, are on `Module`;
the copy for `Object` is on `Object`.

## Instance methods

### Class#name

<pre class="fmrb-sig"><code>name() -&gt; <a href="../String/">String</a></code></pre>

Return class name as string

```ruby
obj.class.name
```

### Class#new

<pre class="fmrb-sig"><code>new(*untyped arguments) -&gt; untyped</code></pre>

Make an instance of the class

```ruby
k = Ball
b = k.new(1, 2)
```

### Class#superclass

<pre class="fmrb-sig"><code>superclass() -&gt; (Class | nil)</code></pre>

Return the parent class

```ruby
Integer.superclass  #=> Numeric
```

---

*Generated from the API signatures (`sig/`) of fmruby-core develop@8c8dcc7b.*
