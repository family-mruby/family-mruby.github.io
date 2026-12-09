# Fiber

Code that can stop and go on later

`resume` runs it, and a `Fiber.yield` inside stops it, handing a value out.
The next `resume` goes on from there. An app's body is a Task, so this is a
**Fiber inside a Task**. `Enumerator#next` uses a Fiber too.
```ruby
f = Fiber.new do
  Fiber.yield 1
  2
end
f.resume  #=> 1
f.resume  #=> 2
f.alive?  #=> false
```

## Class methods

### Fiber.new

<pre class="fmrb-sig"><code>new() { (*untyped arguments) -&gt; untyped } -&gt; Fiber</code></pre>

Make the block a Fiber (it does not run yet)

```ruby
f = Fiber.new { |x| Fiber.yield x * 2 }
```

### Fiber.yield

<pre class="fmrb-sig"><code>yield(*untyped values) -&gt; untyped</code></pre>

Stop and hand a value to the resumer

```ruby
Fiber.yield frame
```

### Fiber.current

<pre class="fmrb-sig"><code>current() -&gt; Fiber</code></pre>

The Fiber running now

```ruby
me = Fiber.current
```

## Instance methods

### Fiber#resume

<pre class="fmrb-sig"><code>resume(*untyped arguments) -&gt; untyped</code></pre>

Run it, going on from where it stopped

The first resume's arguments go to the block; later ones become the value of
`Fiber.yield`. Resuming a finished Fiber raises FiberError.
```ruby
v = f.resume(3)
```

### Fiber#alive?

<pre class="fmrb-sig"><code>alive?() -&gt; bool</code></pre>

Whether it has not finished

```ruby
f.resume while f.alive?
```

### Fiber#transfer

<pre class="fmrb-sig"><code>transfer(*untyped arguments) -&gt; untyped</code></pre>

Switch to this Fiber, with no way back

Unlike `resume`, finishing does not return to the caller; switch back with
`transfer` from the other side. Inside a Fiber entered by transfer,
`Task.pass` and `sleep` do not work (RuntimeError, or the whole VM waits).
Use `resume` normally.
```ruby
main = Fiber.current
f = Fiber.new { main.transfer(:back) }
f.transfer  #=> :back
```

---

*Generated from the API signatures (`sig/`) of fmruby-core develop@811ec0b0.*
