# String

A string (UTF-8)

Positions in `length` and `[]` count **characters**, not bytes; use
`bytesize`, `getbyte` and `byteslice` for binary data. `+` makes a new
string each time, so build in a loop with `<<`.
Pass a `Regexp` (`/.../`) for a pattern. `scan`, `match`, `match?` and `=~`
are added when the app first uses a `Regexp` (passing `/.../` is enough;
called with a String before that they raise NoMethodError).

## Instance methods

### String#!

<pre class="fmrb-sig"><code>!() -&gt; bool</code></pre>

Return logical NOT

A string is always true, so this is always false.
```ruby
!"a"  #=> false
```

### String#%

<pre class="fmrb-sig"><code>%(untyped arguments) -&gt; String</code></pre>

Format values into the string

The same directives as `format`; pass two or more values as an array.
```ruby
"%03d" % 7        #=> "007"
"%d-%s" % [1, "a"] #=> "1-a"
```

### String#*

<pre class="fmrb-sig"><code>*(<a href="../Integer/">Integer</a> count) -&gt; String</code></pre>

Repeat string specified number of times

Handy for a rule or for padding; 0 gives an empty string.
```ruby
"-" * 39
"\x00" * 16  # a 16-byte buffer
```

### String#+

<pre class="fmrb-sig"><code>+(String other) -&gt; String</code></pre>

Concatenate strings

Every `+` makes a new string; build up with `<<` inside a loop instead.
```ruby
a = "foo" + "bar"
```

### String#+@

<pre class="fmrb-sig"><code>+@() -&gt; String</code></pre>

Return a string that may be changed

```ruby
s = +""
s << "abc"
```

### String#-@

<pre class="fmrb-sig"><code>-@() -&gt; String</code></pre>

Return a frozen string

```ruby
NAME = -"title"
```

### String#<

<pre class="fmrb-sig"><code>&lt;(String other) -&gt; bool</code></pre>

Check if lexicographically smaller

```ruby
"abc" < "abd"  #=> true
```

### String#<<

<pre class="fmrb-sig"><code>&lt;&lt;(String | <a href="../Integer/">Integer</a> string_or_codepoint) -&gt; String</code></pre>

Append string or character code

It changes the string in place, so it beats `+`. An integer is appended as
a character code.
```ruby
buf = ""
buf << "a"
buf << 65  # "A"
```

### String#<=

<pre class="fmrb-sig"><code>&lt;=(String other) -&gt; bool</code></pre>

Check if lexicographically less than or equal

```ruby
"abc" <= "abc"  #=> true
```

### String#<=>

<pre class="fmrb-sig"><code>&lt;=&gt;(String other) -&gt; <a href="../Integer/">Integer</a></code></pre>

Compare lexicographically. Returns -1, 0 or 1

Used as the comparison when sorting.
```ruby
"a" <=> "b"  #=> -1
```

### String#==

<pre class="fmrb-sig"><code>==(untyped other) -&gt; bool</code></pre>

Perform equality comparison

Compares the contents, not whether they are the same object.
```ruby
"abc" == "abc"  #=> true
```

### String#===

<pre class="fmrb-sig"><code>===(untyped other) -&gt; bool</code></pre>

Perform equality comparison (for case statements)

```ruby
case s
when "quit" then finish
end
```

### String#>

<pre class="fmrb-sig"><code>&gt;(String other) -&gt; bool</code></pre>

Check if lexicographically greater

```ruby
"b" > "a"  #=> true
```

### String#>=

<pre class="fmrb-sig"><code>&gt;=(String other) -&gt; bool</code></pre>

Check if lexicographically greater than or equal

```ruby
"b" >= "b"  #=> true
```

### String#[]

<pre class="fmrb-sig"><code>[](untyped index_or_range, ?untyped length_or_group) -&gt; (String | nil)</code></pre>

Get character or substring at specified position

The position counts **characters**, not bytes; outside the string it is
nil.
```ruby
s[0]
s[0, 3]
s[1..2]
"k=12"[/\d+/]          #=> "12"
"k=12"[/(\w)=(\d+)/, 1]  #=> "k"
```

### String#[]=

<pre class="fmrb-sig"><code>[]=(
  untyped index_or_range,
  untyped length_or_replacement,
  ?String replacement
) -&gt; String</code></pre>

Replace the character or substring there

The length may change: one character can become three.
```ruby
s[0] = "X"
s[0, 2] = "ab"
```

### String#append_as_bytes

<pre class="fmrb-sig"><code>append_as_bytes(String | <a href="../Integer/">Integer</a> bytes) -&gt; String</code></pre>

Append bytes without checking them

**One argument only** (an Integer is one byte). It does not check the result is valid UTF-8.
```ruby
s = "".dup
s.append_as_bytes(0xE3)
```

### String#ascii_only?

<pre class="fmrb-sig"><code>ascii_only?() -&gt; bool</code></pre>

Whether it has only ASCII characters

```ruby
"abc".ascii_only?  #=> true
```

### String#b

<pre class="fmrb-sig"><code>b() -&gt; String</code></pre>

Return a copy that counts bytes

In the copy `length` and `[]` count bytes; the original is unchanged.
```ruby
"あ".b.length  #=> 3
```

### String#between?

<pre class="fmrb-sig"><code>between?(String min, String max) -&gt; bool</code></pre>

Whether it lies between two values

```ruby
"b".between?("a", "c")  #=> true
```

### String#byteindex

<pre class="fmrb-sig"><code>byteindex(String | <a href="../Regexp/">Regexp</a> substring, ?<a href="../Integer/">Integer</a> offset) -&gt; (<a href="../Integer/">Integer</a> | nil)</code></pre>

Return the byte position of a substring

The position counts **bytes** (`index` counts characters). nil when it is not there.
```ruby
"あい".byteindex("い")  #=> 3
```

### String#byterindex

<pre class="fmrb-sig"><code>byterindex(String substring, ?<a href="../Integer/">Integer</a> offset) -&gt; (<a href="../Integer/">Integer</a> | nil)</code></pre>

Return the last byte position of a substring

```ruby
"a/b/c".byterindex("/")  #=> 3
```

### String#bytes

<pre class="fmrb-sig"><code>bytes() -&gt; <a href="../Array/">Array</a>[<a href="../Integer/">Integer</a>]</code></pre>

Return byte sequence of string as array

It builds an array, so it costs on a long string; for one byte use
`getbyte`.
```ruby
"AB".bytes  #=> [65, 66]
```

### String#bytesize

<pre class="fmrb-sig"><code>bytesize() -&gt; <a href="../Integer/">Integer</a></code></pre>

Return the size in bytes, not characters

**Use this for binary data.** `length` counts a Japanese character as one,
so the two differ.
```ruby
"あ".bytesize  #=> 3
"あ".length    #=> 1
```

### String#byteslice

<pre class="fmrb-sig"><code>byteslice(<a href="../Integer/">Integer</a> start, ?<a href="../Integer/">Integer</a> length) -&gt; (String | nil)
byteslice(<a href="../Range/">Range</a> range) -&gt; (String | nil)</code></pre>

Cut out a part by byte offset and byte length

Returns length bytes from byte start as a new string.
**Both count bytes.** A Japanese character is 3 bytes (UTF-8),
so a position from `[]`, `slice`, `length` or `index` (which
count characters) lands in the wrong place once the string holds
Japanese. Pair it with `bytesize` and `getbyte`, which count bytes.

A negative start counts from the end; a length past the end stops at
the end. A start right at the end (`bytesize`) gives ""; a start past
it, or a negative length, gives **nil** (no exception), so put
`.to_s` before another string method. Cutting inside a character does
not stop it: you get the broken bytes.

Without length you get that one byte (nil from the end on). A
range of bytes (`2..4`) works too.
```ruby
s = "あいう"
s.byteslice(3, 3)   #=> "い"
s[1]                #=> "い"
s.byteslice(9, 1)   #=> ""
s.byteslice(10, 1)  #=> nil
rest = s.byteslice(3,
  s.bytesize - 3).to_s
```

### String#bytesplice

<pre class="fmrb-sig"><code>bytesplice(<a href="../Integer/">Integer</a> start, <a href="../Integer/">Integer</a> length, String replacement) -&gt; String</code></pre>

Replace a range of bytes

**Changes the receiver.** Start and length are bytes; one in the middle of a character raises.
```ruby
s.bytesplice(0, 3, "x")
```

### String#capitalize

<pre class="fmrb-sig"><code>capitalize() -&gt; String</code></pre>

Return it with the first letter capitalized

```ruby
"abc".capitalize  #=> "Abc"
```

### String#capitalize!

<pre class="fmrb-sig"><code>capitalize!() -&gt; (String | nil)</code></pre>

Capitalize the first letter in place

nil when nothing changed.
```ruby
s.capitalize!
```

### String#casecmp

<pre class="fmrb-sig"><code>casecmp(String other) -&gt; (<a href="../Integer/">Integer</a> | nil)</code></pre>

Compare ignoring case

```ruby
"a".casecmp("A")  #=> 0
```

### String#casecmp?

<pre class="fmrb-sig"><code>casecmp?(String other) -&gt; (bool | nil)</code></pre>

Whether equal ignoring case

```ruby
"AbC".casecmp?("abc")  #=> true
```

### String#center

<pre class="fmrb-sig"><code>center(<a href="../Integer/">Integer</a> width, ?String padding) -&gt; String</code></pre>

Center it in a width, padding both sides

The width counts **characters**, not screen width; a full-width character counts as 1.
```ruby
"ab".center(6, "*")  #=> "**ab**"
```

### String#chars

<pre class="fmrb-sig"><code>chars() -&gt; <a href="../Array/">Array</a>[String]</code></pre>

Return characters of string as array

Japanese splits per character too.
```ruby
"あい".chars  #=> ["あ", "い"]
```

### String#chomp

<pre class="fmrb-sig"><code>chomp() -&gt; String</code></pre>

Return string with trailing newline removed

Drops the newline that `gets` leaves on.
```ruby
line.chomp
```

### String#chomp!

<pre class="fmrb-sig"><code>chomp!() -&gt; (String | nil)</code></pre>

Remove trailing newline destructively

**Returns nil when there was no newline**, not the string.
```ruby
line.chomp!
```

### String#chop

<pre class="fmrb-sig"><code>chop() -&gt; String</code></pre>

Return it without the last character

```ruby
"abc".chop  #=> "ab"
```

### String#chop!

<pre class="fmrb-sig"><code>chop!() -&gt; (String | nil)</code></pre>

Remove the last character in place

```ruby
s.chop!
```

### String#chr

<pre class="fmrb-sig"><code>chr() -&gt; String</code></pre>

Return the first character

```ruby
"abc".chr  #=> "a"
```

### String#clear

<pre class="fmrb-sig"><code>clear() -&gt; String</code></pre>

Clear string contents

Reuses the same object.
```ruby
buf.clear
```

### String#codepoints

<pre class="fmrb-sig"><code>codepoints() -&gt; <a href="../Array/">Array</a>[<a href="../Integer/">Integer</a>]</code></pre>

Return the code points as an array

```ruby
"あa".codepoints  #=> [12354, 97]
```

### String#concat

<pre class="fmrb-sig"><code>concat(*String | <a href="../Integer/">Integer</a> others) -&gt; String</code></pre>

Append to the receiver

An Integer appends the character with that code point.
```ruby
s.concat("a", "b")
```

### String#count

<pre class="fmrb-sig"><code>count(String characters) -&gt; <a href="../Integer/">Integer</a></code></pre>

Count the characters from a set

The argument is **a set of characters** (written as for `tr`, `a-z` too), not a substring.
```ruby
"hello".count("l")   #=> 2
"hello".count("lo")  #=> 3
```

### String#delete

<pre class="fmrb-sig"><code>delete(String characters) -&gt; String</code></pre>

Return it without the characters from a set

The argument is a set of characters, as for `count`.
```ruby
"hello".delete("l")  #=> "heo"
```

### String#delete!

<pre class="fmrb-sig"><code>delete!(String characters) -&gt; (String | nil)</code></pre>

Delete characters from a set in place

```ruby
s.delete!(" ")
```

### String#delete_prefix

<pre class="fmrb-sig"><code>delete_prefix(String prefix) -&gt; String</code></pre>

Return it without a leading string

```ruby
"/home/a".delete_prefix("/home/")
```

### String#delete_prefix!

<pre class="fmrb-sig"><code>delete_prefix!(String prefix) -&gt; (String | nil)</code></pre>

Remove a leading string in place

```ruby
path.delete_prefix!("/")
```

### String#delete_suffix

<pre class="fmrb-sig"><code>delete_suffix(String suffix) -&gt; String</code></pre>

Return it without a trailing string

```ruby
"a.rb".delete_suffix(".rb")  #=> "a"
```

### String#delete_suffix!

<pre class="fmrb-sig"><code>delete_suffix!(String suffix) -&gt; (String | nil)</code></pre>

Remove a trailing string in place

```ruby
name.delete_suffix!(".txt")
```

### String#downcase

<pre class="fmrb-sig"><code>downcase() -&gt; String</code></pre>

Return string converted to lowercase

**Only ASCII letters** change.
```ruby
"ABC".downcase  #=> "abc"
```

### String#downcase!

<pre class="fmrb-sig"><code>downcase!() -&gt; (String | nil)</code></pre>

Convert to lowercase destructively

**nil when nothing changed.**
```ruby
s.downcase!
```

### String#dump

<pre class="fmrb-sig"><code>dump() -&gt; String</code></pre>

Return it with escapes, in quotes

```ruby
"a\n".dump  #=> "\"a\\n\""
```

### String#each_byte

<pre class="fmrb-sig"><code>each_byte() { (<a href="../Integer/">Integer</a> byte) -&gt; untyped } -&gt; self</code></pre>

Execute block for each byte

**A block call costs about 0.4ms.** On a long string, `while` with
`getbyte` is faster.
```ruby
s.each_byte do |b|
  n += b
end
```

### String#each_char

<pre class="fmrb-sig"><code>each_char() { (String character) -&gt; untyped } -&gt; self</code></pre>

Execute block for each character

```ruby
s.each_char do |c|
  draw(c)
end
```

### String#each_codepoint

<pre class="fmrb-sig"><code>each_codepoint() { (<a href="../Integer/">Integer</a> codepoint) -&gt; untyped } -&gt; self</code></pre>

Run the block for each code point

```ruby
s.each_codepoint { |c| p c }
```

### String#each_line

<pre class="fmrb-sig"><code>each_line(
  ?String separator,
  ?chomp: bool
) { (String line) -&gt; untyped } -&gt; String</code></pre>

Execute block for each line

**`chomp: true` drops the newlines.**
```ruby
text.each_line(chomp: true) do |l|
  handle(l)
end
```

### String#empty?

<pre class="fmrb-sig"><code>empty?() -&gt; bool</code></pre>

Check if string is empty

```ruby
return if s.empty?
```

### String#end_with?

<pre class="fmrb-sig"><code>end_with?(String suffix) -&gt; bool</code></pre>

Check if ends with specified string

Used to check a file extension. Strings only (a `Regexp` is a TypeError).
```ruby
if path.end_with?(".rb")
```

### String#getbyte

<pre class="fmrb-sig"><code>getbyte(<a href="../Integer/">Integer</a> index) -&gt; (<a href="../Integer/">Integer</a> | nil)</code></pre>

Get byte value at specified position

**The way to read binary data.** nil outside the string.
```ruby
b = data.getbyte(4)
```

### String#gsub

<pre class="fmrb-sig"><code>gsub(
  String | <a href="../Regexp/">Regexp</a> pattern,
  ?String | <a href="../Hash/">Hash</a>[String, String] replacement
) ?{ (String match) -&gt; untyped } -&gt; String</code></pre>

Return it with every match replaced

The pattern is a String or a `Regexp`. Replace with a string or a block; in
the string `\0` is the match and `\1` the first group. With a `Regexp` a
Hash keyed by the matched text works too.
```ruby
"a-b-c".gsub("-", "+")  #=> "a+b+c"
"a1b22".gsub(/\d+/, "#")  #=> "a#b#"
s.gsub("x") { |m| m.upcase }
```

### String#gsub!

<pre class="fmrb-sig"><code>gsub!(
  String | <a href="../Regexp/">Regexp</a> pattern,
  ?String | <a href="../Hash/">Hash</a>[String, String] replacement
) ?{ (String match) -&gt; untyped } -&gt; (String | nil)</code></pre>

Replace every match in place

nil when nothing was replaced. The pattern is a String or a `Regexp`.
```ruby
s.gsub!("\t", "  ")
```

### String#hex

<pre class="fmrb-sig"><code>hex() -&gt; <a href="../Integer/">Integer</a></code></pre>

Read it as a hexadecimal number

```ruby
"ff".hex  #=> 255
```

### String#insert

<pre class="fmrb-sig"><code>insert(<a href="../Integer/">Integer</a> index, String other) -&gt; String</code></pre>

Insert a string at a position

```ruby
"ac".insert(1, "b")  #=> "abc"
```

### String#lines

<pre class="fmrb-sig"><code>lines() -&gt; <a href="../Array/">Array</a>[String]</code></pre>

Return the lines as an array

Each line keeps its newline; `split("\n")` drops them.
```ruby
"a\nb\n".lines  #=> ["a\n", "b\n"]
```

### String#next

<pre class="fmrb-sig"><code>next() -&gt; String</code></pre>

Return the successor ("az" to "ba")

```ruby
"a9".next  #=> "b0"
```

### String#next!

<pre class="fmrb-sig"><code>next!() -&gt; String</code></pre>

Replace it with its successor

```ruby
s.next!
```

### String#oct

<pre class="fmrb-sig"><code>oct() -&gt; <a href="../Integer/">Integer</a></code></pre>

Read it as an octal number

```ruby
"17".oct  #=> 15
```

### String#partition

<pre class="fmrb-sig"><code>partition(String | <a href="../Regexp/">Regexp</a> separator) -&gt; <a href="../Array/">Array</a>[String]</code></pre>

Split in three at the first separator

Without the separator: `[self, "", ""]`.
```ruby
"a=b=c".partition("=")
#=> ["a", "=", "b=c"]
```

### String#prepend

<pre class="fmrb-sig"><code>prepend(*String others) -&gt; String</code></pre>

Prepend to the receiver

```ruby
"b".prepend("a")  #=> "ab"
```

### String#replace

<pre class="fmrb-sig"><code>replace(String other) -&gt; String</code></pre>

Replace the contents

```ruby
s.replace("new")
```

### String#reverse

<pre class="fmrb-sig"><code>reverse() -&gt; String</code></pre>

Return the characters in reverse order

```ruby
"あいう".reverse  #=> "ういあ"
```

### String#reverse!

<pre class="fmrb-sig"><code>reverse!() -&gt; String</code></pre>

Reverse the characters in place

```ruby
s.reverse!
```

### String#rpartition

<pre class="fmrb-sig"><code>rpartition(String | <a href="../Regexp/">Regexp</a> separator) -&gt; <a href="../Array/">Array</a>[String]</code></pre>

Split in three at the last separator

```ruby
"a=b=c".rpartition("=")
#=> ["a=b", "=", "c"]
```

### String#scrub

<pre class="fmrb-sig"><code>scrub(?String replacement) -&gt; String</code></pre>

Return it with invalid bytes replaced

Replaces bytes that are not valid UTF-8; U+FFFD when no replacement is given.
```ruby
"a\xffb".scrub("?")  #=> "a?b"
```

### String#setbyte

<pre class="fmrb-sig"><code>setbyte(<a href="../Integer/">Integer</a> index, <a href="../Integer/">Integer</a> byte) -&gt; <a href="../Integer/">Integer</a></code></pre>

Set the byte value at a position

**There is no `Array#pack`**, so make a `"\x00" * n` buffer and write the
bytes in.
```ruby
buf = "\x00" * 4
buf.setbyte(0, 0x12)
```

### String#include?

<pre class="fmrb-sig"><code>include?(String other) -&gt; bool</code></pre>

Check if contains specified string

Measured at 1.7ms -- do not call it on every pass of a loop.
```ruby
if s.include?("err")
```

### String#index

<pre class="fmrb-sig"><code>index(
  String | <a href="../Regexp/">Regexp</a> | <a href="../Integer/">Integer</a> substring_or_codepoint,
  ?<a href="../Integer/">Integer</a> offset
) -&gt; (<a href="../Integer/">Integer</a> | nil)</code></pre>

Return first position of specified string

**nil when it is not there.** The second argument says where to start.
```ruby
i = s.index("=")
j = s.index(",", i + 1)
k = s.index(/\d/)
```

### String#rindex

<pre class="fmrb-sig"><code>rindex(String | <a href="../Regexp/">Regexp</a> substring, ?<a href="../Integer/">Integer</a> offset) -&gt; (<a href="../Integer/">Integer</a> | nil)</code></pre>

Return the last position of a substring

Returns the **character** position (a Japanese character counts as 1), or **nil**
when it is not found. `offset` (the end of the string when left out) is where the
search starts; nothing after it is looked at. Takes a String or a `Regexp` (no
Integer).
```ruby
path.rindex("/")      #=> 8
path.rindex(".", 5)
```

### String#inspect

<pre class="fmrb-sig"><code>inspect() -&gt; String</code></pre>

Return string representation for debugging

Adds quotes and escapes; what you want in a log line.
```ruby
p s
```

### String#intern

<pre class="fmrb-sig"><code>intern() -&gt; <a href="../Symbol/">Symbol</a></code></pre>

Convert to symbol

The same as `to_sym`.
```ruby
"name".intern  #=> :name
```

### String#length

<pre class="fmrb-sig"><code>length() -&gt; <a href="../Integer/">Integer</a></code></pre>

Return string length

**Counts UTF-8 characters.** For bytes, use `bytesize`.
```ruby
"あい".length  #=> 2
```

### String#size

<pre class="fmrb-sig"><code>size() -&gt; <a href="../Integer/">Integer</a></code></pre>

Return string length

The same as `length`.
```ruby
s.size
```

### String#ljust

<pre class="fmrb-sig"><code>ljust(<a href="../Integer/">Integer</a> width, ?String padding) -&gt; String</code></pre>

Return string left-justified to specified width

For laying out a table. The width counts characters, so a mix with
Japanese will not line up.
```ruby
"id".ljust(8)
"id".ljust(8, ".")
```

### String#lstrip

<pre class="fmrb-sig"><code>lstrip() -&gt; String</code></pre>

Return string with leading whitespace removed

```ruby
"  a".lstrip  #=> "a"
```

### String#lstrip!

<pre class="fmrb-sig"><code>lstrip!() -&gt; (String | nil)</code></pre>

Remove leading whitespace destructively

**nil when nothing changed.**
```ruby
s.lstrip!
```

### String#ord

<pre class="fmrb-sig"><code>ord() -&gt; <a href="../Integer/">Integer</a></code></pre>

Return character code of first character

**The first character only.**
```ruby
"A".ord  #=> 65
```

### String#rjust

<pre class="fmrb-sig"><code>rjust(<a href="../Integer/">Integer</a> width, ?String padding) -&gt; String</code></pre>

Return string right-justified to specified width

For lining numbers up on the right.
```ruby
n.to_s.rjust(4)
"7".rjust(3, "0")  #=> "007"
```

### String#rstrip

<pre class="fmrb-sig"><code>rstrip() -&gt; String</code></pre>

Return string with trailing whitespace removed

```ruby
"a  ".rstrip  #=> "a"
```

### String#rstrip!

<pre class="fmrb-sig"><code>rstrip!() -&gt; (String | nil)</code></pre>

Remove trailing whitespace destructively

**nil when nothing changed.**
```ruby
s.rstrip!
```

### String#slice

<pre class="fmrb-sig"><code>slice(
  untyped index_or_range,
  ?untyped length_or_group
) -&gt; (String | nil)</code></pre>

Get character or substring at specified position

The same as `[]`.
```ruby
s.slice(0, 3)
```

### String#slice!

<pre class="fmrb-sig"><code>slice!(
  untyped index_or_range,
  ?untyped length_or_group
) -&gt; (String | nil)</code></pre>

Cut a part out and remove it

Positions count characters; nil outside the string.
```ruby
s = "abc".dup
s.slice!(1)  #=> "b"
```

### String#split

<pre class="fmrb-sig"><code>split(?String | <a href="../Regexp/">Regexp</a> separator, ?<a href="../Integer/">Integer</a> limit) -&gt; <a href="../Array/">Array</a>[String]</code></pre>

Split by delimiter and return array

**With no argument it splits on whitespace.** A limit keeps the rest
together -- what you want for a `key=value` line. The separator can be a
`Regexp`.
```ruby
"a,b,c".split(",")
"a, b;c".split(/[,;] */)
"k=a=b".split("=", 2)
```

### String#scan

<pre class="fmrb-sig"><code>scan(String | <a href="../Regexp/">Regexp</a> pattern) ?{ (untyped match) -&gt; untyped } -&gt; untyped</code></pre>

Collect every match of a pattern

With groups `( )` it is an array of arrays of the groups. With a block it calls
the block for each match and returns the receiver.
```ruby
"a1b22".scan(/\d+/)  #=> ["1", "22"]
"a=1,b=2".scan(/(\w)=(\d)/)
#=> [["a", "1"], ["b", "2"]]
```

### String#match

<pre class="fmrb-sig"><code>match(String | <a href="../Regexp/">Regexp</a> pattern, ?<a href="../Integer/">Integer</a> position) -&gt; (<a href="../MatchData/">MatchData</a> | nil)</code></pre>

Return the match of a pattern

**nil** when it does not match. The second argument is the character position
to start from. A String is read as a pattern (`"a.c"` is `/a.c/`).
```ruby
m = "k=12".match(/(\w+)=(\d+)/)
if m
  key = m[1]
end
```

### String#match?

<pre class="fmrb-sig"><code>match?(String | <a href="../Regexp/">Regexp</a> pattern, ?<a href="../Integer/">Integer</a> position) -&gt; bool</code></pre>

Whether it matches a pattern

Unlike `match`, it does not change `$~` or `Regexp.last_match`.
```ruby
if name.match?(/\.rb\z/)
```

### String#=~

<pre class="fmrb-sig"><code>=~(<a href="../Regexp/">Regexp</a> pattern) -&gt; (<a href="../Integer/">Integer</a> | nil)</code></pre>

Return where a pattern matches

The character position, or **nil**. The right side is a `Regexp` (a String is a
TypeError).
```ruby
if line =~ /^(\w+):/
  key = $1
end
```

### String#squeeze

<pre class="fmrb-sig"><code>squeeze(?String characters) -&gt; String</code></pre>

Collapse runs of the same character

```ruby
"aaab  c".squeeze  #=> "ab c"
```

### String#squeeze!

<pre class="fmrb-sig"><code>squeeze!(?String characters) -&gt; (String | nil)</code></pre>

Collapse runs in place

```ruby
s.squeeze!(" ")
```

### String#start_with?

<pre class="fmrb-sig"><code>start_with?(String | <a href="../Regexp/">Regexp</a> prefix) -&gt; bool</code></pre>

Check if starts with specified string

```ruby
if line.start_with?("#")
```

### String#strip

<pre class="fmrb-sig"><code>strip() -&gt; String</code></pre>

Return the string without surrounding whitespace

The usual first step when reading a settings file.
```ruby
key = parts[0].strip
```

### String#strip!

<pre class="fmrb-sig"><code>strip!() -&gt; (String | nil)</code></pre>

Remove leading and trailing whitespace destructively

**nil when nothing changed.**
```ruby
s.strip!
```

### String#sub

<pre class="fmrb-sig"><code>sub(
  String | <a href="../Regexp/">Regexp</a> pattern,
  ?String | <a href="../Hash/">Hash</a>[String, String] replacement
) ?{ (String match) -&gt; untyped } -&gt; String</code></pre>

Return it with the first match replaced

The pattern is a String or a `Regexp`. Replace with a string or a block (as in `gsub`).
```ruby
"a-b-c".sub("-", "+")  #=> "a+b-c"
"a1b2".sub(/\d/, "#")  #=> "a#b2"
```

### String#sub!

<pre class="fmrb-sig"><code>sub!(
  String | <a href="../Regexp/">Regexp</a> pattern,
  ?String | <a href="../Hash/">Hash</a>[String, String] replacement
) ?{ (String match) -&gt; untyped } -&gt; (String | nil)</code></pre>

Replace the first match in place

```ruby
s.sub!(" ", "_")
```

### String#succ

<pre class="fmrb-sig"><code>succ() -&gt; String</code></pre>

Return the successor (same as next)

```ruby
"az".succ  #=> "ba"
```

### String#succ!

<pre class="fmrb-sig"><code>succ!() -&gt; String</code></pre>

Replace it with its successor

```ruby
s.succ!
```

### String#swapcase

<pre class="fmrb-sig"><code>swapcase() -&gt; String</code></pre>

Return it with the case swapped

```ruby
"aB".swapcase  #=> "Ab"
```

### String#swapcase!

<pre class="fmrb-sig"><code>swapcase!() -&gt; (String | nil)</code></pre>

Swap the case in place

```ruby
s.swapcase!
```

### String#to_f

<pre class="fmrb-sig"><code>to_f() -&gt; <a href="../Float/">Float</a></code></pre>

Convert to floating point number

**0.0 when it does not start with a number** -- it never raises.
```ruby
"1.5".to_f  #=> 1.5
```

### String#to_i

<pre class="fmrb-sig"><code>to_i(?<a href="../Integer/">Integer</a> base) -&gt; <a href="../Integer/">Integer</a></code></pre>

Convert to integer

**0 when it does not start with a number.** Pass 16 to read hex.
```ruby
"12".to_i     #=> 12
"ff".to_i(16) #=> 255
```

### String#to_s

<pre class="fmrb-sig"><code>to_s() -&gt; String</code></pre>

Return self as string

Returns itself.
```ruby
s.to_s
```

### String#to_sym

<pre class="fmrb-sig"><code>to_sym() -&gt; <a href="../Symbol/">Symbol</a></code></pre>

Convert to symbol

**A symbol is never freed**, so do not make them from arbitrary input.
```ruby
"name".to_sym  #=> :name
```

### String#tr

<pre class="fmrb-sig"><code>tr(String source, String replacement) -&gt; String</code></pre>

Return string with characters replaced

Maps **character to character**; it does not replace a whole substring.
```ruby
"a-b".tr("-", "_")  #=> "a_b"
```

### String#tr!

<pre class="fmrb-sig"><code>tr!(String source, String replacement) -&gt; (String | nil)</code></pre>

Replace characters destructively

**nil when nothing changed.**
```ruby
s.tr!("-", "_")
```

### String#tr_s

<pre class="fmrb-sig"><code>tr_s(String source, String replacement) -&gt; String</code></pre>

Translate characters, squeezing the runs

```ruby
"aabb".tr_s("ab", "xy")  #=> "xy"
```

### String#tr_s!

<pre class="fmrb-sig"><code>tr_s!(String source, String replacement) -&gt; (String | nil)</code></pre>

tr_s in place

```ruby
s.tr_s!("ab", "xy")
```

### String#unpack

<pre class="fmrb-sig"><code>unpack(String template) -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

Decode the bytes into values by a template

The template is `Array#pack`'s (C, n, N, v, V, a, A and so on).
```ruby
"AB".unpack("C*")  #=> [65, 66]
w, h = data.unpack("nn")
```

### String#unpack1

<pre class="fmrb-sig"><code>unpack1(String template) -&gt; untyped</code></pre>

Decode the first value

```ruby
"\x01\x02".unpack1("n")  #=> 258
```

### String#upcase

<pre class="fmrb-sig"><code>upcase() -&gt; String</code></pre>

Return string converted to uppercase

```ruby
"abc".upcase  #=> "ABC"
```

### String#upcase!

<pre class="fmrb-sig"><code>upcase!() -&gt; (String | nil)</code></pre>

Convert to uppercase destructively

**nil when nothing changed.**
```ruby
s.upcase!
```

### String#upto

<pre class="fmrb-sig"><code>upto(String last, ?bool exclusive) { (String s) -&gt; untyped } -&gt; self</code></pre>

Run the block for each string up to a last one

```ruby
"a".upto("c") { |s| p s }
```

---

*Generated from the API signatures (`sig/`) of fmruby-core develop@90c2bb8f.*
