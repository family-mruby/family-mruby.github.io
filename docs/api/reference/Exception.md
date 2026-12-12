# Exception

The base class of every exception

A bare `rescue => e` catches `StandardError` and its subclasses. Naming `Exception`
also catches running out of memory (`NoMemoryError`) and of stack (`SystemStackError`).

## Class methods

### Exception.exception

<pre class="fmrb-sig"><code>exception(?<a href="../String/">String</a> message) -&gt; Exception</code></pre>

Make an exception (same as new)

```ruby
RuntimeError.exception("x")
```

### Exception.new

<pre class="fmrb-sig"><code>new(?<a href="../String/">String</a> message) -&gt; Exception</code></pre>

Make an exception

Usually written `raise ArgumentError, "bad size"`; `new` is seldom called directly.
Without a text, `message` is the name of the class.

```ruby
e = RuntimeError.new("no map")
e.message   #=> "no map"
```

## Instance methods

### Exception#exception

<pre class="fmrb-sig"><code>exception(?<a href="../String/">String</a> message) -&gt; Exception</code></pre>

Return it, or a copy with another message

```ruby
e2 = e.exception("again")
```

### Exception#message

<pre class="fmrb-sig"><code>message() -&gt; <a href="../String/">String</a></code></pre>

The exception's text

```ruby
begin
  Integer("x")
rescue => e
  show(e.message)
end
```

### Exception#set_backtrace

<pre class="fmrb-sig"><code>set_backtrace(<a href="../Array/">Array</a>[<a href="../String/">String</a>] backtrace) -&gt; <a href="../Array/">Array</a>[<a href="../String/">String</a>]</code></pre>

Set the backtrace

```ruby
e.set_backtrace(caller)
```

### Exception#to_s

<pre class="fmrb-sig"><code>to_s() -&gt; <a href="../String/">String</a></code></pre>

The exception's text (same as message)

```ruby
puts e.to_s
```

### Exception#inspect

<pre class="fmrb-sig"><code>inspect() -&gt; <a href="../String/">String</a></code></pre>

The text with the class name

Suited to a log line.

```ruby
Log.error(e.inspect)
```

### Exception#backtrace

<pre class="fmrb-sig"><code>backtrace() -&gt; <a href="../Array/">Array</a>[<a href="../String/">String</a>]?</code></pre>

Where the exception was raised

An Array of "file:line" strings; nil or empty when the place is not known.

```ruby
bt = e.backtrace
Log.error(bt[0]) if bt && bt[0]
```

---

*Generated from the API signatures (`sig/`) of fmruby-core develop@8c8dcc7b.*
