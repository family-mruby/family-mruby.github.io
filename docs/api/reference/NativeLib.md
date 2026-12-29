# NativeLib

A C library that was added later

Opens and calls a C library that a PC made into machine code (`.fnl`),
with no change of the firmware. It is meant for the Ruby inside a gem (as
in `quirc`). tools/native_lib/fnl.rb makes the file, sdk/c/fmrb_nlib.h says
how the C is written.

The apps that open the same library share one copy of its code. What the
library allocates comes from the pool of the app that opened it, and goes
back with `close` or when the app ends.

**It is machine code: only put files there that you trust.** A wrong
library can stop the whole machine. Not in the browser build
(`NativeLib::LoadError`).
```ruby
lib = NativeLib.open(
  "/home/lib/ruby/gems/x-1/native")
lib.call(:add, 1, 2)
lib.close
```

## Class methods

### NativeLib.cpu

<pre class="fmrb-sig"><code>cpu() -&gt; <a href="../String/">String</a>?</code></pre>

The name of this machine's CPU

It names the file that is opened. nil in the browser build, which cannot
run machine code.
```ruby
NativeLib.cpu  # => "esp32p4"
```

### NativeLib.open

<pre class="fmrb-sig"><code>open(<a href="../String/">String</a> dir) -&gt; NativeLib</code></pre>

Open the file for this machine

Takes the one for the CPU out of `esp32p4.fnl`, `esp32s3.fnl` and
`x86_64.fnl`. `NativeLib::LoadError` when it cannot be opened.
```ruby
dir = File.dirname(__dir__)
lib = NativeLib.open("#{dir}/native")
```

## Instance methods

### NativeLib#call

<pre class="fmrb-sig"><code>call(<a href="../Symbol/">Symbol</a> name, *untyped args) -&gt; untyped</code></pre>

Call a function of the library

Up to 8 arguments. The function decides what it takes and gives
(Integer, Float, String, nil, or a number that stands for a thing of the
library). A wrong count or an unknown function is an ArgumentError, a
wrong type a TypeError, a failure of the library `NativeLib::Error`. The
app waits until it returns.
```ruby
lib.call(:add, 40, 2)  # => 42
```

### NativeLib#close

<pre class="fmrb-sig"><code>close() -&gt; nil</code></pre>

Close it and give its memory back

Without it, the collector does this once the object is unused, and the
system when the app ends. Calling it twice is fine.
```ruby
lib.close
```

---

*Generated from the API signatures (`sig/`) of fmruby-core develop@90c2bb8f.*
