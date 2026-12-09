# Float

A floating-point number

Arithmetic and comparison with `Integer` work. **Do not compare floats with `==`**;
compare the size of the difference. Dividing by 0.0 does not
raise; it gives Infinity. `to_i` truncates and `round` rounds.

## Instance methods

### Float#%

<pre class="fmrb-sig"><code>%(<a href="../Integer/">Integer</a> | Float other) -&gt; Float</code></pre>

Calculate modulo

```ruby
5.5 % 2.0  #=> 1.5
```

### Float#*

<pre class="fmrb-sig"><code>*(<a href="../Integer/">Integer</a> | Float other) -&gt; Float</code></pre>

Perform multiplication

```ruby
x * 0.5
```

### Float#**

<pre class="fmrb-sig"><code>**(<a href="../Integer/">Integer</a> | Float other) -&gt; Float</code></pre>

Calculate power

```ruby
2.0 ** 0.5
```

### Float#+

<pre class="fmrb-sig"><code>+(<a href="../Integer/">Integer</a> | Float other) -&gt; Float</code></pre>

Perform addition

```ruby
x + 1.0
```

### Float#+@

<pre class="fmrb-sig"><code>+@() -&gt; Float</code></pre>

Unary plus operator. Returns self

```ruby
+x
```

### Float#-

<pre class="fmrb-sig"><code>-(<a href="../Integer/">Integer</a> | Float other) -&gt; Float</code></pre>

Perform subtraction

```ruby
x - 1.0
```

### Float#-@

<pre class="fmrb-sig"><code>-@() -&gt; Float</code></pre>

Unary minus operator. Inverts sign

```ruby
-x
```

### Float#/

<pre class="fmrb-sig"><code>/(<a href="../Integer/">Integer</a> | Float other) -&gt; Float</code></pre>

Perform division

Dividing by 0.0 does not raise; it gives Infinity.
```ruby
x / 2.0
```

### Float#<

<pre class="fmrb-sig"><code>&lt;(<a href="../Integer/">Integer</a> | Float other) -&gt; bool</code></pre>

Perform less than comparison

```ruby
if x < 1.0
```

### Float#<=

<pre class="fmrb-sig"><code>&lt;=(<a href="../Integer/">Integer</a> | Float other) -&gt; bool</code></pre>

Perform less than or equal comparison

```ruby
if x <= 1.0
```

### Float#<=>

<pre class="fmrb-sig"><code>&lt;=&gt;(<a href="../Integer/">Integer</a> | Float other) -&gt; (<a href="../Integer/">Integer</a> | nil)</code></pre>

Compare. Returns -1, 0 or 1

```ruby
a <=> b
```

### Float#==

<pre class="fmrb-sig"><code>==(untyped other) -&gt; bool</code></pre>

Perform equality comparison

**Do not compare floats with ==**; rounding drifts. Compare the size of
the difference.
```ruby
(a - b).abs < 0.001
```

### Float#===

<pre class="fmrb-sig"><code>===(untyped other) -&gt; bool</code></pre>

Equality as `case` uses it

```ruby
case x
when 1.0 then hit
end
```

### Float#>

<pre class="fmrb-sig"><code>&gt;(<a href="../Integer/">Integer</a> | Float other) -&gt; bool</code></pre>

Perform greater than comparison

```ruby
if x > 0.0
```

### Float#>=

<pre class="fmrb-sig"><code>&gt;=(<a href="../Integer/">Integer</a> | Float other) -&gt; bool</code></pre>

Perform greater than or equal comparison

```ruby
if x >= 0.0
```

### Float#abs

<pre class="fmrb-sig"><code>abs() -&gt; Float</code></pre>

Get absolute value

```ruby
d = (a - b).abs
```

### Float#between?

<pre class="fmrb-sig"><code>between?(<a href="../Integer/">Integer</a> | Float min, <a href="../Integer/">Integer</a> | Float max) -&gt; bool</code></pre>

Whether it lies between two values

```ruby
v.between?(0.0, 1.0)
```

### Float#ceil

<pre class="fmrb-sig"><code>ceil(?<a href="../Integer/">Integer</a> ndigits) -&gt; (<a href="../Integer/">Integer</a> | Float)</code></pre>

Round up (to a number of digits)

An Integer without digits, a Float with them.
```ruby
3.11.ceil     #=> 4
3.11.ceil(1)  #=> 3.2
```

### Float#div

<pre class="fmrb-sig"><code>div(<a href="../Integer/">Integer</a> | Float other) -&gt; <a href="../Integer/">Integer</a></code></pre>

Integer quotient, rounding down

```ruby
7.5.div(2)  #=> 3
```

### Float#divmod

<pre class="fmrb-sig"><code>divmod(<a href="../Integer/">Integer</a> | Float other) -&gt; <a href="../Array/">Array</a>[<a href="../Integer/">Integer</a> | Float]</code></pre>

Return the quotient and the remainder

```ruby
7.5.divmod(2)  #=> [3, 1.5]
```

### Float#fdiv

<pre class="fmrb-sig"><code>fdiv(<a href="../Integer/">Integer</a> | Float other) -&gt; Float</code></pre>

Divide

```ruby
x.fdiv(2)
```

### Float#finite?

<pre class="fmrb-sig"><code>finite?() -&gt; bool</code></pre>

Whether it is finite

```ruby
v.finite?
```

### Float#floor

<pre class="fmrb-sig"><code>floor(?<a href="../Integer/">Integer</a> ndigits) -&gt; (<a href="../Integer/">Integer</a> | Float)</code></pre>

Round down (to a number of digits)

```ruby
3.19.floor(1)  #=> 3.1
```

### Float#infinite?

<pre class="fmrb-sig"><code>infinite?() -&gt; (<a href="../Integer/">Integer</a> | nil)</code></pre>

Whether infinite: 1, -1 or nil

```ruby
(1.0 / 0).infinite?  #=> 1
```

### Float#nan?

<pre class="fmrb-sig"><code>nan?() -&gt; bool</code></pre>

Whether it is NaN

```ruby
(0.0 / 0.0).nan?  #=> true
```

### Float#quo

<pre class="fmrb-sig"><code>quo(<a href="../Integer/">Integer</a> | Float other) -&gt; Float</code></pre>

Divide (same as fdiv)

```ruby
x.quo(2)
```

### Float#round

<pre class="fmrb-sig"><code>round(?<a href="../Integer/">Integer</a> ndigits) -&gt; (<a href="../Integer/">Integer</a> | Float)</code></pre>

Round to the nearest

**Without ndigits, or with 0 or less, it returns an Integer; with 1 or more, a
Float.** A negative ndigits rounds at the tens, hundreds and so on (`1234.5.round(-2)`
is 1200). **A half goes away from zero** (`2.5.round` is 3, `-2.5.round` is -3). nan
and infinity raise FloatDomainError.
```ruby
3.14159.round(2)   #=> 3.14
2.5.round          #=> 3
```

### Float#step

<pre class="fmrb-sig"><code>step(
  <a href="../Integer/">Integer</a> | Float limit,
  ?<a href="../Integer/">Integer</a> | Float step
) { (Float x) -&gt; untyped } -&gt; self</code></pre>

Run the block stepping up to a limit

```ruby
0.0.step(1.0, 0.5) { |x| p x }
```

### Float#to_f

<pre class="fmrb-sig"><code>to_f() -&gt; Float</code></pre>

Return self as floating point number

Returns the number itself.
```ruby
x.to_f
```

### Float#to_i

<pre class="fmrb-sig"><code>to_i() -&gt; <a href="../Integer/">Integer</a></code></pre>

Convert to integer (truncate)

**Truncates** rather than rounding; a negative number moves toward zero.
```ruby
1.9.to_i   #=> 1
(-1.9).to_i #=> -1
```

### Float#to_s

<pre class="fmrb-sig"><code>to_s() -&gt; <a href="../String/">String</a></code></pre>

Convert to string

```ruby
x.to_s
```

### Float#truncate

<pre class="fmrb-sig"><code>truncate(?<a href="../Integer/">Integer</a> ndigits) -&gt; (<a href="../Integer/">Integer</a> | Float)</code></pre>

Truncate toward zero

```ruby
-2.7.truncate  #=> -2
```

### Float#clamp

<pre class="fmrb-sig"><code>clamp(
  <a href="../Integer/">Integer</a> | Float | <a href="../Range/">Range</a> min,
  ?<a href="../Integer/">Integer</a> | Float max
) -&gt; (<a href="../Integer/">Integer</a> | Float)</code></pre>

Keep it inside a range

Takes the two ends, or a range.
```ruby
a = a.clamp(0.0, 1.0)
```

### Float#positive?

<pre class="fmrb-sig"><code>positive?() -&gt; bool</code></pre>

Whether it is greater than zero

```ruby
vx.positive?
```

### Float#negative?

<pre class="fmrb-sig"><code>negative?() -&gt; bool</code></pre>

Whether it is less than zero

```ruby
vx.negative?
```

---

*Generated from the API signatures (`sig/`) of fmruby-core develop@811ec0b0.*
