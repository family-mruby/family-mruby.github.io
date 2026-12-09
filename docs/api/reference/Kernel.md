# Kernel

Output, random numbers, Proc helpers

The line `puts` writes goes to the log, not the screen. `print` adds no newline.
`rand` is CRuby's: with max left out it returns a Float from 0 up to, but not
including, 1. `proc`, `lambda` and `->` turn a block into a Proc.

## Constants

| Name | Type | What it is |
|---|---|---|
| <span class="fmrb-name">`MSG_TASK_KERNEL`</span> | [`Integer`](Integer.md) | The kernel's task id (0) |
| <span class="fmrb-name">`MSG_TASK_HOST`</span> | [`Integer`](Integer.md) | The host task's id (1) |
| <span class="fmrb-name">`MSG_TASK_SYSTEM`</span> | [`Integer`](Integer.md) | The system app's task id (2) |

## Class methods

### Kernel.send_message

<pre class="fmrb-sig"><code>send_message(
  <a href="../Integer/">Integer</a> task_id,
  <a href="../Integer/">Integer</a> msg_type,
  <a href="../String/">String</a> data,
  ?<a href="../Integer/">Integer</a> timeout_ms
) -&gt; bool</code></pre>

Put a raw string on a task's queue

task_id is from 0 to below the limit (9 on the devices) (**outside it**
**raises ArgumentError**). data is at most 64 bytes (**more raises**
**ArgumentError**). `timeout_ms` (100 when left out) is how long to wait
while the queue is full.

**It returns true when sent.** It returns **false** when the task has no
queue or the queue stays full for timeout_ms; no exception is raised.
```ruby
Kernel.send_message(0, 1, "key_down:13")
```

### Kernel.receive_message

<pre class="fmrb-sig"><code>receive_message(<a href="../Integer/">Integer</a> task_id, ?<a href="../Integer/">Integer</a> timeout_ms) -&gt; <a href="../Array/">Array</a>[untyped]?</code></pre>

Take one message off a task's queue

Returns a `[type, string]` array, or **nil** when nothing came within
timeout_ms (1000 when left out). task_id outside 0 to below the limit
(9 on the devices) raises ArgumentError, and a task with no queue raises
**RuntimeError**, not nil.
**Passing the app's own number reads the very queue `_spin` reads.**
```ruby
msg = Kernel.receive_message(2, 5000)
type, data = msg if msg
```

### Kernel.broadcast_message

<pre class="fmrb-sig"><code>broadcast_message(
  <a href="../Integer/">Integer</a> msg_type,
  <a href="../String/">String</a> data,
  ?<a href="../Integer/">Integer</a> timeout_ms
) -&gt; <a href="../Integer/">Integer</a></code></pre>

Put a raw string on every queue

Puts the same message on **every registered queue** and returns how many
took it. A full queue is waited for up to `timeout_ms` (10 when left
out) each. data is at most 64 bytes (more raises ArgumentError).
```ruby
n = Kernel.broadcast_message(99, "bye")
```

### Kernel.message_queue_exists?

<pre class="fmrb-sig"><code>message_queue_exists?(<a href="../Integer/">Integer</a> task_id) -&gt; bool</code></pre>

Whether a task has a queue

task_id outside 0 to below the limit (9 on the devices) raises
ArgumentError.
```ruby
ready = Kernel.message_queue_exists?(0)
```

## Instance methods

### Kernel#Array

<pre class="fmrb-sig"><code>Array(untyped object) -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

Convert to an array

An array stays as it is, anything else becomes one element. **nil gives `[nil]`.**
```ruby
Array([1, 2])  #=> [1, 2]
```

### Kernel#Float

<pre class="fmrb-sig"><code>Float(untyped object) -&gt; <a href="../Float/">Float</a></code></pre>

Convert to a Float, raising if it cannot

Unlike `to_f`, a string that is not a number raises ArgumentError.
```ruby
Float("1.5")  #=> 1.5
```

### Kernel#Hash

<pre class="fmrb-sig"><code>Hash(untyped object) -&gt; <a href="../Hash/">Hash</a>[untyped, untyped]</code></pre>

Convert to a hash

```ruby
Hash(nil)  #=> {}
```

### Kernel#Integer

<pre class="fmrb-sig"><code>Integer(untyped object, ?<a href="../Integer/">Integer</a> base) -&gt; <a href="../Integer/">Integer</a></code></pre>

Convert to an Integer, raising if it cannot

Unlike `to_i` (which gives 0), a string that is not a number raises ArgumentError. Reads `0x` and `0b`.
```ruby
Integer("0x1f")  #=> 31
Integer("12", 8)  #=> 10
```

### Kernel#String

<pre class="fmrb-sig"><code>String(untyped object) -&gt; <a href="../String/">String</a></code></pre>

Convert to a string

```ruby
String(12)  #=> "12"
```

### Kernel#caller

<pre class="fmrb-sig"><code>caller(?<a href="../Integer/">Integer</a> start, ?<a href="../Integer/">Integer</a> length) -&gt; <a href="../Array/">Array</a>[<a href="../String/">String</a>]</code></pre>

Return the calling stack

```ruby
puts caller.first
```

### Kernel#eval

<pre class="fmrb-sig"><code>eval(
  <a href="../String/">String</a> code,
  ?<a href="../Binding/">Binding</a>? binding,
  ?<a href="../String/">String</a> file,
  ?<a href="../Integer/">Integer</a> line
) -&gt; untyped</code></pre>

Run a string as Ruby

It compiles on the spot, which is slow; do not call it every frame. With a
`binding`, the local variables there are visible. file and line are what
errors show as the place.
```ruby
eval("1 + 2")  #=> 3
x = 5
eval("x + 1", binding)  #=> 6
eval(src, nil, "level1.rb", 1)
```

### Kernel#fail

<pre class="fmrb-sig"><code>fail(?untyped exception, ?<a href="../String/">String</a> message) -&gt; bot</code></pre>

Raise an exception (same as raise)

```ruby
fail ArgumentError, "bad"
```

### Kernel#format

<pre class="fmrb-sig"><code>format(<a href="../String/">String</a> format, *untyped arguments) -&gt; <a href="../String/">String</a></code></pre>

Format values into a string

The same as `sprintf`: d, f, s, x, o, b, e with width, precision, `0` and `-`.
```ruby
format("%05.2f", 3.14159)  #=> "03.14"
format("%3d|%-4s|%x", 7, "ab", 255)
```

### Kernel#p

<pre class="fmrb-sig"><code>p(*untyped objects) -&gt; untyped</code></pre>

Inspect and output object

Prints the `inspect` form and hands the value back, so it can sit inside
an expression.
```ruby
p x
y = p compute
```

### Kernel#print

<pre class="fmrb-sig"><code>print(*untyped objects) -&gt; nil</code></pre>

Output object

**No newline.**
```ruby
print "loading"
```

### Kernel#puts

<pre class="fmrb-sig"><code>puts(*untyped objects) -&gt; nil</code></pre>

Output object with newline

**The line goes to the log**, not the screen: `docker logs fmruby_core` in
the simulation, the serial port on a device. It calls `$stdout.puts`, so
it writes as `IO#puts` does (an Array one line per element). A script run
from the shell prints on the shell's screen.
```ruby
puts "started"
```

### Kernel#rand

<pre class="fmrb-sig"><code>rand(?<a href="../Integer/">Integer</a> | <a href="../Float/">Float</a> | <a href="../Range/">Range</a> max) -&gt; (<a href="../Integer/">Integer</a> | <a href="../Float/">Float</a>)</code></pre>

Return a random number

As in CRuby (it draws from the same sequence as `Random.rand`). **With max left
out or 0 it returns a Float from 0 up to, but not including, 1.** With an Integer
max it returns an integer **from 0 up to, but not including, max** (a negative
max counts as its absolute value; a Float max is truncated to an Integer). With
a Range, a number in it (`rand(1..6)`). Seeding with `srand` makes the sequence
repeatable. The sequence differs with the word size (32 bits on an ESP32 and in
the browser build, 64 in the simulation and the native program).
```ruby
x = rand(10)    #=> 0..9
d = rand(1..6)
f = rand        #=> 0.0...1.0
```

### Kernel#srand

<pre class="fmrb-sig"><code>srand(?<a href="../Integer/">Integer</a> seed) -&gt; <a href="../Integer/">Integer</a></code></pre>

Seed the random numbers

Seeds the sequence `rand`, `Random.rand`, `shuffle` and `sample` draw from, and
returns the previous seed. The same seed gives the same sequence (replaying a
level, tests). Without seed it picks a new one from the time and the state.
```ruby
srand(42)
a = rand(100)
```

### Kernel#require

<pre class="fmrb-sig"><code>require(<a href="../String/">String</a> path) -&gt; bool</code></pre>

Load a Ruby file

false when already loaded (it is read once). Write the path in full.
```ruby
require "/app/game/x/panels"
```

### Kernel#usleep

<pre class="fmrb-sig"><code>usleep(<a href="../Integer/">Integer</a> microseconds) -&gt; <a href="../Integer/">Integer</a></code></pre>

Wait for microseconds

Other tasks run meanwhile; short waits round to the OS tick.
```ruby
usleep(500)
```

### Kernel#yield

<pre class="fmrb-sig"><code>yield(*untyped arguments) -&gt; untyped</code></pre>

Call the block that was given

Calls the block it was given; **calling it without one raises**, so check
`block_given?`.
```ruby
yield(v) if block_given?
```

### Kernel#proc

<pre class="fmrb-sig"><code>proc() { (untyped argument) -&gt; untyped } -&gt; <a href="../Proc/">Proc</a></code></pre>

Create Proc object

**It cannot capture an outer local** under Spinel. Pass what a stored
block needs as an ivar or an argument.
```ruby
f = proc { |v| draw(v) }
```

### Kernel#lambda

<pre class="fmrb-sig"><code>lambda() { (untyped argument) -&gt; untyped } -&gt; <a href="../Proc/">Proc</a></code></pre>

Create lambda expression

It differs from `proc` in argument checking and in what `return` does.
```ruby
f = lambda { |v| v * 2 }
```

### Kernel#->

<pre class="fmrb-sig"><code>-&gt;(untyped argument) { (untyped block_argument) -&gt; untyped } -&gt; <a href="../Proc/">Proc</a></code></pre>

The short spelling of lambda

The short spelling of `lambda`.
```ruby
f = ->(v) { v * 2 }
f.call(3)
```

### Kernel#catch

<pre class="fmrb-sig"><code>catch(?untyped tag) { (untyped tag) -&gt; untyped } -&gt; untyped</code></pre>

Run the block until a matching throw

A `throw` with the same tag leaves the block, and its value is returned (the
block's value when nothing is thrown). For leaving nested loops at once.
Without tag, a new object is passed to the block.
```ruby
hit = catch(:found) do
  rows.each do |r|
    r.each { |c| throw :found, c if c.ok }
  end
  nil
end
```

### Kernel#throw

<pre class="fmrb-sig"><code>throw(untyped tag, ?untyped value) -&gt; bot</code></pre>

Leave to the catch with the same tag

Without a matching `catch`, UncaughtThrowError.
```ruby
throw :found, cell
```

### Kernel#binding

<pre class="fmrb-sig"><code>binding() -&gt; <a href="../Binding/">Binding</a></code></pre>

A Binding with the local variables here

```ruby
eval("x + 1", binding)
```

---

*Generated from the API signatures (`sig/`) of fmruby-core develop@811ec0b0.*
