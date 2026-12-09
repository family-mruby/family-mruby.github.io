# Random

A sequence of random numbers that can be seeded

Fixing the seed with `Random.new(seed)` makes the sequence repeatable (replaying
a level, tests). The sequence differs with the word size (32 bits on an ESP32 and
in the browser build, 64 in the simulation and the native program). There is no
`Random.new_seed` and no `Random::DEFAULT`.
```ruby
r = Random.new(42)
x = r.rand(10)
```

## Class methods

### Random.new

<pre class="fmrb-sig"><code>new(?<a href="../Integer/">Integer</a> seed) -&gt; Random</code></pre>

Create a random number generator

Without seed it starts from a seed picked from the time and the state.
```ruby
r = Random.new(7)
```

### Random.rand

<pre class="fmrb-sig"><code>rand(?<a href="../Integer/">Integer</a> | <a href="../Float/">Float</a> | <a href="../Range/">Range</a> max) -&gt; (<a href="../Integer/">Integer</a> | <a href="../Float/">Float</a>)</code></pre>

A random number from the default sequence

The sequence `Kernel#rand` draws from. No argument gives a Float from 0 up to,
but not including, 1; an Integer max an integer from 0 up to max - 1; a Range a
number in it. **A negative max raises ArgumentError** (`Kernel#rand` takes its
absolute value).
```ruby
f = Random.rand
```

### Random.srand

<pre class="fmrb-sig"><code>srand(?<a href="../Integer/">Integer</a> seed) -&gt; <a href="../Integer/">Integer</a></code></pre>

Seed the default sequence

What `Kernel#srand` does. Returns the previous seed.
```ruby
Random.srand(42)
```

### Random.bytes

<pre class="fmrb-sig"><code>bytes(<a href="../Integer/">Integer</a> size) -&gt; <a href="../String/">String</a></code></pre>

Random bytes from the default sequence

A binary string of size bytes. It comes from the seeded sequence; use
`Random.urandom` for keys and the like.
```ruby
b = Random.bytes(4)
```

### Random.urandom

<pre class="fmrb-sig"><code>urandom(<a href="../Integer/">Integer</a> size) -&gt; <a href="../String/">String</a></code></pre>

Random bytes from the platform

esp_random() (the hardware RNG) on an ESP32, /dev/urandom elsewhere (in the
browser, crypto.getRandomValues). Not affected by any seed.
```ruby
key = Random.urandom(16)
```

## Instance methods

### Random#rand

<pre class="fmrb-sig"><code>rand(?<a href="../Integer/">Integer</a> | <a href="../Float/">Float</a> | <a href="../Range/">Range</a> max) -&gt; (<a href="../Integer/">Integer</a> | <a href="../Float/">Float</a>)</code></pre>

A random number from this sequence

The argument means what it does for `Random.rand`.
```ruby
r = Random.new(1)
d = r.rand(1..6)
```

### Random#srand

<pre class="fmrb-sig"><code>srand(?<a href="../Integer/">Integer</a> seed) -&gt; <a href="../Integer/">Integer</a></code></pre>

Seed this sequence again

Returns the previous seed. Without seed it picks one from the time and the state.
```ruby
r.srand(3)
```

### Random#bytes

<pre class="fmrb-sig"><code>bytes(<a href="../Integer/">Integer</a> size) -&gt; <a href="../String/">String</a></code></pre>

Random bytes from this sequence

```ruby
b = r.bytes(8)
```

---

*Generated from the API signatures (`sig/`) of fmruby-core develop@811ec0b0.*
