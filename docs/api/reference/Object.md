# Object

A copy for calls with Object as the receiver

A copy for calls with Object itself as the receiver, as in
`Object.const_defined?(:X)`. It does the same as Module#const_defined?
(Object is a kind of Module).

## Class methods

### Object.const_defined?

<pre class="fmrb-sig"><code>const_defined?(<a href="../Symbol/">Symbol</a> | <a href="../String/">String</a> name, ?bool inherit) -&gt; bool</code></pre>

Whether a constant is defined

```ruby
Object.const_defined?(:Digest)
```

### Object.methods

<pre class="fmrb-sig"><code>methods() -&gt; <a href="../Array/">Array</a>[<a href="../Symbol/">Symbol</a>]</code></pre>

get object method list

For finding out what an object answers to.
```ruby
p obj.methods
```

## Instance methods

### Object#<=>

<pre class="fmrb-sig"><code>&lt;=&gt;(untyped other) -&gt; <a href="../Integer/">Integer</a></code></pre>

Comparison operator

0 for the same object, nil otherwise.
```ruby
a <=> b
```

### Object#!=

<pre class="fmrb-sig"><code>!=(untyped other) -&gt; bool</code></pre>

Perform inequality comparison

```ruby
if a != b
```

### Object#==

<pre class="fmrb-sig"><code>==(untyped other) -&gt; bool</code></pre>

Perform equality comparison

**By default it asks whether they are the same object.** Define it
yourself to compare contents.
```ruby
if a == b
```

### Object#===

<pre class="fmrb-sig"><code>===(untyped other) -&gt; bool</code></pre>

Judge case equality

```ruby
case v
when Integer then n
end
```

### Object#attr_accessor

<pre class="fmrb-sig"><code>attr_accessor(*<a href="../Symbol/">Symbol</a> names) -&gt; nil</code></pre>

Define a reader and a writer

Gives both a reader and a writer. Written inside the class.
```ruby
class Foo
  attr_accessor :x, :y
end
```

### Object#attr_reader

<pre class="fmrb-sig"><code>attr_reader(*<a href="../Symbol/">Symbol</a> names) -&gt; nil</code></pre>

Define a reader

**Reader only.**
```ruby
attr_reader :id
```

### Object#attr_writer

<pre class="fmrb-sig"><code>attr_writer(*<a href="../Symbol/">Symbol</a> names) -&gt; nil</code></pre>

Define writers for instance variables

```ruby
attr_writer :speed
```

### Object#block_given?

<pre class="fmrb-sig"><code>block_given?() -&gt; bool</code></pre>

Whether a block was given

Check before you `yield`.
```ruby
yield(v) if block_given?
```

### Object#class

<pre class="fmrb-sig"><code>class() -&gt; <a href="../Class/">Class</a></code></pre>

Return object class

```ruby
obj.class.name
```

### Object#clone

<pre class="fmrb-sig"><code>clone(?freeze: bool) -&gt; self</code></pre>

Copy it, frozen state and all

```ruby
b = a.clone
```

### Object#define_singleton_method

<pre class="fmrb-sig"><code>define_singleton_method(<a href="../Symbol/">Symbol</a> name) { (*untyped arguments) -&gt; untyped } -&gt; <a href="../Symbol/">Symbol</a></code></pre>

Define a method on this object alone

```ruby
o.define_singleton_method(:hi) { 1 }
```

### Object#dup

<pre class="fmrb-sig"><code>dup() -&gt; self</code></pre>

Duplicate object

**A shallow copy**: what is inside is shared, not copied.
```ruby
b = a.dup
```

### Object#equal?

<pre class="fmrb-sig"><code>equal?(untyped other) -&gt; bool</code></pre>

Whether it is the same object (identity)

**Asks for the same object, not the same value** (unlike `==`). Two strings with
equal contents that were built separately give false.
```ruby
a.equal?(b)
```

### Object#exit

<pre class="fmrb-sig"><code>exit(?<a href="../Integer/">Integer</a> status) -&gt; nil</code></pre>

End the app

Ends the app; the window is tidied up for you.
```ruby
exit
```

### Object#frozen?

<pre class="fmrb-sig"><code>frozen?() -&gt; bool</code></pre>

Whether it is frozen

```ruby
s.frozen?
```

### Object#include

<pre class="fmrb-sig"><code>include(*untyped modules) -&gt; nil</code></pre>

Mix a module in

**A bare constant is not found through the including class** in picoruby;
write `self.class::NAME`.
```ruby
class Foo
  include Bar
end
```

### Object#extend

<pre class="fmrb-sig"><code>extend(*untyped modules) -&gt; nil</code></pre>

Add a module to this object alone

Adds the module to that one object.
```ruby
obj.extend(Bar)
```

### Object#freeze

<pre class="fmrb-sig"><code>freeze() -&gt; self</code></pre>

Make the object unmodifiable

Returns the object itself. Changing a frozen String, Array or Hash afterwards raises
**FrozenError**. Integer, Symbol, nil, true and false are left as they are (they
cannot change anyway). Use it to protect a constant Array or Hash.
```ruby
NAMES = ["a", "b"].freeze
```

### Object#inspect

<pre class="fmrb-sig"><code>inspect() -&gt; <a href="../String/">String</a></code></pre>

Return string representation for debugging

```ruby
p obj
```

### Object#instance_of?

<pre class="fmrb-sig"><code>instance_of?(untyped klass) -&gt; bool</code></pre>

Whether it is exactly of that class

Parent classes do not count (`is_a?` counts them).
```ruby
1.instance_of?(Integer)  #=> true
```

### Object#instance_variable_defined?

<pre class="fmrb-sig"><code>instance_variable_defined?(<a href="../Symbol/">Symbol</a> name) -&gt; bool</code></pre>

Whether an instance variable is set

```ruby
instance_variable_defined?(:@x)
```

### Object#instance_variable_get

<pre class="fmrb-sig"><code>instance_variable_get(<a href="../Symbol/">Symbol</a> name) -&gt; untyped</code></pre>

Read an instance variable by name

```ruby
o.instance_variable_get(:@x)
```

### Object#instance_variable_set

<pre class="fmrb-sig"><code>instance_variable_set(<a href="../Symbol/">Symbol</a> name, untyped value) -&gt; untyped</code></pre>

Set an instance variable by name

```ruby
o.instance_variable_set(:@x, 1)
```

### Object#instance_variables

<pre class="fmrb-sig"><code>instance_variables() -&gt; <a href="../Array/">Array</a>[<a href="../Symbol/">Symbol</a>]</code></pre>

The names of the instance variables

```ruby
p instance_variables
```

### Object#is_a?

<pre class="fmrb-sig"><code>is_a?(untyped class_or_module) -&gt; bool</code></pre>

Check if instance of specified class or module

**There is no `defined?` here**; use this, `const_defined?`, or a rescue.
```ruby
if v.is_a?(Integer)
```

### Object#kind_of?

<pre class="fmrb-sig"><code>kind_of?(untyped class_or_module) -&gt; bool</code></pre>

Whether it is of a class (same as is_a?)

```ruby
x.kind_of?(Numeric)
```

### Object#loop

<pre class="fmrb-sig"><code>loop() { (nil value) -&gt; untyped } -&gt; nil</code></pre>

Repeat forever

**Do not spin inside an app**: the shell can no longer deliver input.
```ruby
loop do
  break if done?
end
```

### Object#methods

<pre class="fmrb-sig"><code>methods() -&gt; <a href="../Array/">Array</a>[<a href="../Symbol/">Symbol</a>]</code></pre>

The names of the methods it answers

```ruby
p 1.methods.size
```

### Object#nil?

<pre class="fmrb-sig"><code>nil?() -&gt; bool</code></pre>

Check if nil

```ruby
return if v.nil?
```

### Object#object_id

<pre class="fmrb-sig"><code>object_id() -&gt; <a href="../Integer/">Integer</a></code></pre>

Return a number unique to the object

```ruby
a.object_id == b.object_id
```

### Object#private

<pre class="fmrb-sig"><code>private(*<a href="../Symbol/">Symbol</a> names) -&gt; nil</code></pre>

Make what follows private

```ruby
private
def helper
end
```

### Object#public

<pre class="fmrb-sig"><code>public(*<a href="../Symbol/">Symbol</a> names) -&gt; nil</code></pre>

Make what follows public

```ruby
public
```

### Object#public_send

<pre class="fmrb-sig"><code>public_send(<a href="../Symbol/">Symbol</a> name, *untyped arguments) -&gt; untyped</code></pre>

Call a public method by name

```ruby
o.public_send(:draw, gfx)
```

### Object#raise

<pre class="fmrb-sig"><code>raise(?untyped exception, ?<a href="../String/">String</a> message) -&gt; bot</code></pre>

Raise an exception

**It ends the app if nothing catches it.** Wrap file work in a `rescue`.
```ruby
raise "bad path"
begin
  risky
rescue => e
  Log.info(e.message)
end
```

### Object#relinquish

<pre class="fmrb-sig"><code>relinquish() -&gt; bool</code></pre>

Give other tasks a turn

Hands the turn to other tasks; drop it into a long calculation and the
screen keeps moving. The same as `Task.pass` (mruby/c's name); returns true.
```ruby
i = 0
while i < 10000
  relinquish if i % 500 == 0
  i += 1
end
```

### Object#respond_to?

<pre class="fmrb-sig"><code>respond_to?(<a href="../Symbol/">Symbol</a> | <a href="../String/">String</a> name, ?bool include_all) -&gt; bool</code></pre>

Whether the object has the method

name is a Symbol or a String. **It does not look at private** (true when the method
exists). Even without the method it is true when `respond_to_missing?` says so
(`include_all` is only passed on to that call). Use it for an API that exists on
some platforms or builds only.
```ruby
GC.respond_to?(:reset_stat)
```

### Object#send

<pre class="fmrb-sig"><code>send(<a href="../Symbol/">Symbol</a> name, *untyped arguments) -&gt; untyped</code></pre>

Call a method by name

```ruby
1.send(:+, 2)  #=> 3
```

### Object#singleton_class

<pre class="fmrb-sig"><code>singleton_class() -&gt; <a href="../Class/">Class</a></code></pre>

Return the object's singleton class

```ruby
o.singleton_class
```

### Object#sleep

<pre class="fmrb-sig"><code>sleep(<a href="../Integer/">Integer</a> | <a href="../Float/">Float</a> duration) -&gt; <a href="../Integer/">Integer</a></code></pre>

Wait, in seconds

Waits in seconds.
```ruby
sleep 1
```

### Object#sleep_ms

<pre class="fmrb-sig"><code>sleep_ms(<a href="../Integer/">Integer</a> milliseconds) -&gt; <a href="../Integer/">Integer</a></code></pre>

Wait, in milliseconds

**Not for use inside an app**: outside `_spin` the tick does not advance
and it never returns. Wait with `Machine.delay_ms`.
```ruby
Machine.delay_ms(50)
```

### Object#sprintf

<pre class="fmrb-sig"><code>sprintf(<a href="../String/">String</a> format, *untyped arguments) -&gt; <a href="../String/">String</a></code></pre>

Format a string

For lining figures up.
```ruby
s = sprintf("%3d%%", n)
```

### Object#to_s

<pre class="fmrb-sig"><code>to_s() -&gt; <a href="../String/">String</a></code></pre>

Return string representation

```ruby
obj.to_s
```

### Object#then

<pre class="fmrb-sig"><code>then() { (self value) -&gt; untyped } -&gt; untyped</code></pre>

Pass itself to the block, return the block's value

```ruby
w = conf[:w].then { |v| v || 320 }
```

### Object#yield_self

<pre class="fmrb-sig"><code>yield_self() { (self value) -&gt; untyped } -&gt; untyped</code></pre>

Same as then

```ruby
n = 3.yield_self { |v| v * 2 }
```

### Object#tap

<pre class="fmrb-sig"><code>tap() { (self value) -&gt; untyped } -&gt; self</code></pre>

Pass itself to the block, return itself

```ruby
list = [].tap { |a| a << 1 }
```

### Object#itself

<pre class="fmrb-sig"><code>itself() -&gt; self</code></pre>

Return itself

```ruby
list.group_by(&:itself)
```

### Object#instance_exec

<pre class="fmrb-sig"><code>instance_exec(*untyped arguments) { (*untyped arguments) -&gt; untyped } -&gt; untyped</code></pre>

Run the block with itself as self, with arguments

```ruby
obj.instance_exec(2) { |x| @a + x }
```

### Object#instance_eval

<pre class="fmrb-sig"><code>instance_eval(
  ?<a href="../String/">String</a> code,
  ?<a href="../String/">String</a> file,
  ?<a href="../Integer/">Integer</a> line
) ?{ (self value) -&gt; untyped } -&gt; untyped</code></pre>

Run code with self as itself

Takes a block or a string (compiled on the spot, so slow).
```ruby
"abcd".instance_eval { size }
"abcd".instance_eval("size")
```

---

*Generated from the API signatures (`sig/`) of fmruby-core develop@90c2bb8f.*
