# Module

Operations on classes and modules

Operations on classes and modules (Module), with a class as the receiver, as in
`Object.const_defined?(:X)`. Implemented in mruby's own src/class.c
(const_defined?) and mruby-metaprog (remove_method).

## Instance methods

### Module#alias_method

<pre class="fmrb-sig"><code>alias_method(<a href="../Symbol/">Symbol</a> new_name, <a href="../Symbol/">Symbol</a> old_name) -&gt; <a href="../Symbol/">Symbol</a></code></pre>

Give a method another name

```ruby
alias_method :size, :length
```

### Module#ancestors

<pre class="fmrb-sig"><code>ancestors() -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

The classes and modules above it

```ruby
String.ancestors
```

### Module#class_eval

<pre class="fmrb-sig"><code>class_eval() { () -&gt; untyped } -&gt; untyped</code></pre>

Run the block inside the class

```ruby
Foo.class_eval { attr_reader :x }
```

### Module#const_defined?

<pre class="fmrb-sig"><code>const_defined?(<a href="../Symbol/">Symbol</a> | <a href="../String/">String</a> name, ?bool inherit) -&gt; bool</code></pre>

Whether a constant is defined

true when name is a constant. **It returns false, not an exception, when the
constant is not there** (use it to see whether a gem is built in). NameError
when name is not shaped like a constant name (it starts with a lowercase letter, ...).

`inherit` (true when left out): true also counts the constants of the parent
classes and of Object; false counts only the ones the receiver holds itself.
```ruby
if Object.const_defined?(:Digest)
  # Digest is there
end
```

### Module#const_get

<pre class="fmrb-sig"><code>const_get(<a href="../Symbol/">Symbol</a> | <a href="../String/">String</a> name) -&gt; untyped</code></pre>

Read a constant by name

```ruby
Object.const_get(:MyApp)
```

### Module#const_set

<pre class="fmrb-sig"><code>const_set(<a href="../Symbol/">Symbol</a> | <a href="../String/">String</a> name, untyped value) -&gt; untyped</code></pre>

Set a constant by name

```ruby
Object.const_set(:MAX, 9)
```

### Module#constants

<pre class="fmrb-sig"><code>constants() -&gt; <a href="../Array/">Array</a>[<a href="../Symbol/">Symbol</a>]</code></pre>

The names of its constants

```ruby
FmrbGfx.constants
```

### Module#define_method

<pre class="fmrb-sig"><code>define_method(<a href="../Symbol/">Symbol</a> name) { (*untyped arguments) -&gt; untyped } -&gt; <a href="../Symbol/">Symbol</a></code></pre>

Define a method from a name and a block

```ruby
define_method(:twice) { |x| x * 2 }
```

### Module#include?

<pre class="fmrb-sig"><code>include?(untyped mod) -&gt; bool</code></pre>

Whether it includes a module

```ruby
Array.include?(Enumerable)  #=> true
```

### Module#instance_methods

<pre class="fmrb-sig"><code>instance_methods(?bool include_inherited) -&gt; <a href="../Array/">Array</a>[<a href="../Symbol/">Symbol</a>]</code></pre>

The names of its instance methods

```ruby
Foo.instance_methods(false)
```

### Module#method_defined?

<pre class="fmrb-sig"><code>method_defined?(<a href="../Symbol/">Symbol</a> | <a href="../String/">String</a> name) -&gt; bool</code></pre>

Whether an instance method is defined

Handy to check, before using it, whether the device's Ruby has a method.
```ruby
Array.method_defined?(:sum)  #=> false
```

### Module#module_eval

<pre class="fmrb-sig"><code>module_eval() { () -&gt; untyped } -&gt; untyped</code></pre>

Run the block inside the module

```ruby
M.module_eval { def hi = 1 }
```

### Module#remove_method

<pre class="fmrb-sig"><code>remove_method(*<a href="../Symbol/">Symbol</a> | <a href="../String/">String</a> names) -&gt; self</code></pre>

Remove methods defined in this class

Removes **only methods defined directly in this receiver**. One inherited from the
parent cannot be removed: NameError ("method 'x' not defined in ...").
Once it is removed, a method of the same name in the parent is called instead.

Names are Symbols or Strings (anything else is a TypeError); several can be
given at once. Returns the receiver (self). FrozenError on a frozen class.
```ruby
self.class.remove_method(:draw_title)
```

### Module#undef_method

<pre class="fmrb-sig"><code>undef_method(*<a href="../Symbol/">Symbol</a> names) -&gt; self</code></pre>

Make a method undefined

```ruby
undef_method :old
```

---

*Generated from the API signatures (`sig/`) of fmruby-core develop@811ec0b0.*
