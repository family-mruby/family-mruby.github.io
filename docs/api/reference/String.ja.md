# String

文字列 (UTF-8)

`length` と `[]` の位置は**文字数**で、バイトではない。バイナリは `bytesize`・`getbyte`・
`byteslice` で扱う。足すたびに新しい文字列ができるので、ループで組み立てるなら `<<`。正規表現は `Regexp` (`/.../`) を渡す。`scan`・`match`・`match?`・`=~` は、アプリが `Regexp` を初めて使ったときに加わる (`/.../` を渡せばその場で使える。先に文字列だけで呼ぶと NoMethodError)。

## インスタンスメソッド

### String#!

<pre class="fmrb-sig"><code>!() -&gt; bool</code></pre>

真偽を反転する

文字列はいつも真なので、これは必ず false。
```ruby
!"a"  #=> false
```

### String#%

<pre class="fmrb-sig"><code>%(untyped arguments) -&gt; String</code></pre>

書式に値を入れた文字列を返す

`format` と同じ書式。値が 2 つ以上なら配列で渡す。
```ruby
"%03d" % 7        #=> "007"
"%d-%s" % [1, "a"] #=> "1-a"
```

### String#*

<pre class="fmrb-sig"><code>*(<a href="../Integer/">Integer</a> count) -&gt; String</code></pre>

文字列を指定の回数くり返す

区切り線や桁そろえの埋め文字を作るのに使う。0 を渡すと空になる。
```ruby
"-" * 39
"\x00" * 16  # 16 バイトの入れ物
```

### String#+

<pre class="fmrb-sig"><code>+(String other) -&gt; String</code></pre>

文字列をつなげる

**足すたびに新しい文字列ができる**ので、ループで組み立てるなら `<<`。
```ruby
a = "foo" + "bar"
```

### String#+@

<pre class="fmrb-sig"><code>+@() -&gt; String</code></pre>

書き換えられる文字列を返す

```ruby
s = +""
s << "abc"
```

### String#-@

<pre class="fmrb-sig"><code>-@() -&gt; String</code></pre>

書き換えない文字列 (凍結) を返す

```ruby
NAME = -"title"
```

### String#<

<pre class="fmrb-sig"><code>&lt;(String other) -&gt; bool</code></pre>

辞書順で前かどうか

```ruby
"abc" < "abd"  #=> true
```

### String#<<

<pre class="fmrb-sig"><code>&lt;&lt;(String | <a href="../Integer/">Integer</a> string_or_codepoint) -&gt; String</code></pre>

文字列か文字コードを末尾に足す

**自分を書き換える**ので `+` より速い。数を渡すと文字コードとして足す。
```ruby
buf = ""
buf << "a"
buf << 65  # "A"
```

### String#<=

<pre class="fmrb-sig"><code>&lt;=(String other) -&gt; bool</code></pre>

辞書順で前か同じかどうか

```ruby
"abc" <= "abc"  #=> true
```

### String#<=>

<pre class="fmrb-sig"><code>&lt;=&gt;(String other) -&gt; <a href="../Integer/">Integer</a></code></pre>

辞書順で比べて -1 / 0 / 1 を返す

並べ替えの比べ物に使う。
```ruby
"a" <=> "b"  #=> -1
```

### String#==

<pre class="fmrb-sig"><code>==(untyped other) -&gt; bool</code></pre>

等しいかどうか

**中身を比べる**。同じ物かどうかではない。
```ruby
"abc" == "abc"  #=> true
```

### String#===

<pre class="fmrb-sig"><code>===(untyped other) -&gt; bool</code></pre>

case での等しさを判定する

```ruby
case s
when "quit" then finish
end
```

### String#>

<pre class="fmrb-sig"><code>&gt;(String other) -&gt; bool</code></pre>

辞書順で後かどうか

```ruby
"b" > "a"  #=> true
```

### String#>=

<pre class="fmrb-sig"><code>&gt;=(String other) -&gt; bool</code></pre>

辞書順で後か同じかどうか

```ruby
"b" >= "b"  #=> true
```

### String#[]

<pre class="fmrb-sig"><code>[](untyped index_or_range, ?untyped length_or_group) -&gt; (String | nil)</code></pre>

その位置の文字か部分文字列を返す

**位置は文字数**で、バイト数ではない。範囲の外は nil。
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

その位置の文字や部分文字列を置き換える

**長さが変わってよい**。1 文字を 3 文字に置き換えてもよい。
```ruby
s[0] = "X"
s[0, 2] = "ab"
```

### String#append_as_bytes

<pre class="fmrb-sig"><code>append_as_bytes(String | <a href="../Integer/">Integer</a> bytes) -&gt; String</code></pre>

バイトを足す (文字として検査しない)

**引数は 1 つだけ** (Integer なら 1 バイト)。UTF-8 として正しいかは見ない。
```ruby
s = "".dup
s.append_as_bytes(0xE3)
```

### String#ascii_only?

<pre class="fmrb-sig"><code>ascii_only?() -&gt; bool</code></pre>

ASCII だけでできているか

```ruby
"abc".ascii_only?  #=> true
```

### String#b

<pre class="fmrb-sig"><code>b() -&gt; String</code></pre>

バイト列として扱う写しを返す

写しは `length` と `[]` がバイトで数える。元の文字列はそのまま。
```ruby
"あ".b.length  #=> 3
```

### String#between?

<pre class="fmrb-sig"><code>between?(String min, String max) -&gt; bool</code></pre>

2 つの値の間にあるか

```ruby
"b".between?("a", "c")  #=> true
```

### String#byteindex

<pre class="fmrb-sig"><code>byteindex(String | <a href="../Regexp/">Regexp</a> substring, ?<a href="../Integer/">Integer</a> offset) -&gt; (<a href="../Integer/">Integer</a> | nil)</code></pre>

部分文字列のバイトの位置を返す

位置は**バイト**で数える (`index` は文字)。無ければ nil。
```ruby
"あい".byteindex("い")  #=> 3
```

### String#byterindex

<pre class="fmrb-sig"><code>byterindex(String substring, ?<a href="../Integer/">Integer</a> offset) -&gt; (<a href="../Integer/">Integer</a> | nil)</code></pre>

後ろから探したバイトの位置を返す

```ruby
"a/b/c".byterindex("/")  #=> 3
```

### String#bytes

<pre class="fmrb-sig"><code>bytes() -&gt; <a href="../Array/">Array</a>[<a href="../Integer/">Integer</a>]</code></pre>

バイトの並びを配列で返す

**配列を作る**ので大きい文字列では重い。1 バイトだけなら `getbyte`。
```ruby
"AB".bytes  #=> [65, 66]
```

### String#bytesize

<pre class="fmrb-sig"><code>bytesize() -&gt; <a href="../Integer/">Integer</a></code></pre>

バイト数を返す (文字数ではない)

**バイナリを扱うならこちら**。`length` は日本語を 1 文字と数えるので食い違う。
```ruby
"あ".bytesize  #=> 3
"あ".length    #=> 1
```

### String#byteslice

<pre class="fmrb-sig"><code>byteslice(<a href="../Integer/">Integer</a> start, ?<a href="../Integer/">Integer</a> length) -&gt; (String | nil)
byteslice(<a href="../Range/">Range</a> range) -&gt; (String | nil)</code></pre>

バイトの位置と長さで切り出す

start バイト目から length バイトを、新しい文字列にして返す。
**位置も長さもバイトで数える**。日本語は 1 文字が 3 バイト (UTF-8)
なので、文字で数える `[]`・`slice`・`length`・`index` の値をそのまま渡すと、日本語の入った文字列では位置がずれる。バイトで数える `bytesize`・`getbyte` と組み合わせる。

start が負なら末尾から数える。length が残りより長ければ末尾まで。
start がちょうど末尾 (`bytesize`) なら ""。それより先か、length
が負なら **nil** (例外は出ない)。続けて文字列のメソッドを呼ぶなら
`.to_s` を挟む。文字の途中で切っても止まらず、欠けた文字のまま返る。

length を省くと、その 1 バイト (末尾から先は nil)。バイトの範囲
(`2..4`) でも呼べる。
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

バイトの範囲を置き換える

**自分を書き換える**。位置と長さはバイトで、文字の途中を指すと例外。
```ruby
s.bytesplice(0, 3, "x")
```

### String#capitalize

<pre class="fmrb-sig"><code>capitalize() -&gt; String</code></pre>

先頭だけ大文字にした文字列を返す

```ruby
"abc".capitalize  #=> "Abc"
```

### String#capitalize!

<pre class="fmrb-sig"><code>capitalize!() -&gt; (String | nil)</code></pre>

先頭だけ大文字にする (自分を書き換える)

変わらなかったときは nil。
```ruby
s.capitalize!
```

### String#casecmp

<pre class="fmrb-sig"><code>casecmp(String other) -&gt; (<a href="../Integer/">Integer</a> | nil)</code></pre>

大文字小文字を区別せず比べる

```ruby
"a".casecmp("A")  #=> 0
```

### String#casecmp?

<pre class="fmrb-sig"><code>casecmp?(String other) -&gt; (bool | nil)</code></pre>

大文字小文字を区別せず等しいか

```ruby
"AbC".casecmp?("abc")  #=> true
```

### String#center

<pre class="fmrb-sig"><code>center(<a href="../Integer/">Integer</a> width, ?String padding) -&gt; String</code></pre>

中央に寄せて幅を埋める

幅は**文字数**で数える (画面の幅ではない)。全角の字も 1 と数える。
```ruby
"ab".center(6, "*")  #=> "**ab**"
```

### String#chars

<pre class="fmrb-sig"><code>chars() -&gt; <a href="../Array/">Array</a>[String]</code></pre>

1 文字ずつの配列を返す

日本語も 1 文字ずつに分かれる。
```ruby
"あい".chars  #=> ["あ", "い"]
```

### String#chomp

<pre class="fmrb-sig"><code>chomp() -&gt; String</code></pre>

末尾の改行を取り除いた文字列を返す

`gets` で読んだ行の改行を落とすのに使う。
```ruby
line.chomp
```

### String#chomp!

<pre class="fmrb-sig"><code>chomp!() -&gt; (String | nil)</code></pre>

末尾の改行を自分から取り除く

**改行が無ければ nil** が返る (文字列ではない)。
```ruby
line.chomp!
```

### String#chop

<pre class="fmrb-sig"><code>chop() -&gt; String</code></pre>

最後の 1 文字を除いた文字列を返す

```ruby
"abc".chop  #=> "ab"
```

### String#chop!

<pre class="fmrb-sig"><code>chop!() -&gt; (String | nil)</code></pre>

最後の 1 文字を除く (自分を書き換える)

```ruby
s.chop!
```

### String#chr

<pre class="fmrb-sig"><code>chr() -&gt; String</code></pre>

最初の 1 文字を返す

```ruby
"abc".chr  #=> "a"
```

### String#clear

<pre class="fmrb-sig"><code>clear() -&gt; String</code></pre>

文字列を空にする

同じ入れ物を使いまわす。
```ruby
buf.clear
```

### String#codepoints

<pre class="fmrb-sig"><code>codepoints() -&gt; <a href="../Array/">Array</a>[<a href="../Integer/">Integer</a>]</code></pre>

文字ごとの符号位置の配列を返す

```ruby
"あa".codepoints  #=> [12354, 97]
```

### String#concat

<pre class="fmrb-sig"><code>concat(*String | <a href="../Integer/">Integer</a> others) -&gt; String</code></pre>

後ろにつなげる (自分を書き換える)

Integer は符号位置として 1 文字を足す。
```ruby
s.concat("a", "b")
```

### String#count

<pre class="fmrb-sig"><code>count(String characters) -&gt; <a href="../Integer/">Integer</a></code></pre>

指定した文字が何個あるか数える

引数は**文字の集まり** (`tr` と同じ書き方、`a-z` も可)。部分文字列の数ではない。
```ruby
"hello".count("l")   #=> 2
"hello".count("lo")  #=> 3
```

### String#delete

<pre class="fmrb-sig"><code>delete(String characters) -&gt; String</code></pre>

指定した文字を除いた文字列を返す

引数は文字の集まり (`count` と同じ)。
```ruby
"hello".delete("l")  #=> "heo"
```

### String#delete!

<pre class="fmrb-sig"><code>delete!(String characters) -&gt; (String | nil)</code></pre>

指定した文字を除く (自分を書き換える)

```ruby
s.delete!(" ")
```

### String#delete_prefix

<pre class="fmrb-sig"><code>delete_prefix(String prefix) -&gt; String</code></pre>

先頭の決まった文字列を除いて返す

```ruby
"/home/a".delete_prefix("/home/")
```

### String#delete_prefix!

<pre class="fmrb-sig"><code>delete_prefix!(String prefix) -&gt; (String | nil)</code></pre>

先頭の決まった文字列を除く (書き換える)

```ruby
path.delete_prefix!("/")
```

### String#delete_suffix

<pre class="fmrb-sig"><code>delete_suffix(String suffix) -&gt; String</code></pre>

末尾の決まった文字列を除いて返す

```ruby
"a.rb".delete_suffix(".rb")  #=> "a"
```

### String#delete_suffix!

<pre class="fmrb-sig"><code>delete_suffix!(String suffix) -&gt; (String | nil)</code></pre>

末尾の決まった文字列を除く (書き換える)

```ruby
name.delete_suffix!(".txt")
```

### String#downcase

<pre class="fmrb-sig"><code>downcase() -&gt; String</code></pre>

小文字にした文字列を返す

**英字だけ**が変わる。
```ruby
"ABC".downcase  #=> "abc"
```

### String#downcase!

<pre class="fmrb-sig"><code>downcase!() -&gt; (String | nil)</code></pre>

自分自身を小文字にする

**変わらなければ nil**。
```ruby
s.downcase!
```

### String#dump

<pre class="fmrb-sig"><code>dump() -&gt; String</code></pre>

エスケープした表記を返す

```ruby
"a\n".dump  #=> "\"a\\n\""
```

### String#each_byte

<pre class="fmrb-sig"><code>each_byte() { (<a href="../Integer/">Integer</a> byte) -&gt; untyped } -&gt; self</code></pre>

1 バイトずつブロックを実行する

**ブロック呼び出しは 1 回 0.4ms** かかる。長い文字列では
`while` と `getbyte` の方が速い。
```ruby
s.each_byte do |b|
  n += b
end
```

### String#each_char

<pre class="fmrb-sig"><code>each_char() { (String character) -&gt; untyped } -&gt; self</code></pre>

1 文字ずつブロックを実行する

```ruby
s.each_char do |c|
  draw(c)
end
```

### String#each_codepoint

<pre class="fmrb-sig"><code>each_codepoint() { (<a href="../Integer/">Integer</a> codepoint) -&gt; untyped } -&gt; self</code></pre>

符号位置ごとにブロックを実行する

```ruby
s.each_codepoint { |c| p c }
```

### String#each_line

<pre class="fmrb-sig"><code>each_line(
  ?String separator,
  ?chomp: bool
) { (String line) -&gt; untyped } -&gt; String</code></pre>

1 行ずつブロックを実行する

**chomp: true で改行を落とせる**。
```ruby
text.each_line(chomp: true) do |l|
  handle(l)
end
```

### String#empty?

<pre class="fmrb-sig"><code>empty?() -&gt; bool</code></pre>

文字列が空かどうか

```ruby
return if s.empty?
```

### String#end_with?

<pre class="fmrb-sig"><code>end_with?(String suffix) -&gt; bool</code></pre>

その文字列で終わるかどうか

拡張子の判定に使う。文字列だけを受ける (`Regexp` は TypeError)。
```ruby
if path.end_with?(".rb")
```

### String#getbyte

<pre class="fmrb-sig"><code>getbyte(<a href="../Integer/">Integer</a> index) -&gt; (<a href="../Integer/">Integer</a> | nil)</code></pre>

その位置のバイト値を返す

**バイナリを読む基本**。範囲の外は nil。
```ruby
b = data.getbyte(4)
```

### String#gsub

<pre class="fmrb-sig"><code>gsub(
  String | <a href="../Regexp/">Regexp</a> pattern,
  ?String | <a href="../Hash/">Hash</a>[String, String] replacement
) ?{ (String match) -&gt; untyped } -&gt; String</code></pre>

一致した所を全部置き換えた文字列を返す

探すのは文字列か `Regexp`。置き換えは文字列かブロック。置き換えの文字列の
`\0` は一致した所、`\1` は 1 つめの組。`Regexp` で探すときは、一致した文字列をキーにしたハッシュも渡せる。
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

一致した所を全部置き換える (書き換える)

置き換えが無かったときは nil。探すのは文字列か `Regexp`。
```ruby
s.gsub!("\t", "  ")
```

### String#hex

<pre class="fmrb-sig"><code>hex() -&gt; <a href="../Integer/">Integer</a></code></pre>

16 進数として読んだ整数を返す

```ruby
"ff".hex  #=> 255
```

### String#insert

<pre class="fmrb-sig"><code>insert(<a href="../Integer/">Integer</a> index, String other) -&gt; String</code></pre>

指定した位置に文字列を入れる (書き換える)

```ruby
"ac".insert(1, "b")  #=> "abc"
```

### String#lines

<pre class="fmrb-sig"><code>lines() -&gt; <a href="../Array/">Array</a>[String]</code></pre>

行ごとに分けた配列を返す

各行は改行を残したまま。除くなら `split("\n")`。
```ruby
"a\nb\n".lines  #=> ["a\n", "b\n"]
```

### String#next

<pre class="fmrb-sig"><code>next() -&gt; String</code></pre>

次の文字列を返す ("az" から "ba")

```ruby
"a9".next  #=> "b0"
```

### String#next!

<pre class="fmrb-sig"><code>next!() -&gt; String</code></pre>

次の文字列にする (書き換える)

```ruby
s.next!
```

### String#oct

<pre class="fmrb-sig"><code>oct() -&gt; <a href="../Integer/">Integer</a></code></pre>

8 進数として読んだ整数を返す

```ruby
"17".oct  #=> 15
```

### String#partition

<pre class="fmrb-sig"><code>partition(String | <a href="../Regexp/">Regexp</a> separator) -&gt; <a href="../Array/">Array</a>[String]</code></pre>

最初の区切りで 3 つに分ける

区切りが無ければ `[自分, "", ""]`。
```ruby
"a=b=c".partition("=")
#=> ["a", "=", "b=c"]
```

### String#prepend

<pre class="fmrb-sig"><code>prepend(*String others) -&gt; String</code></pre>

前につなげる (自分を書き換える)

```ruby
"b".prepend("a")  #=> "ab"
```

### String#replace

<pre class="fmrb-sig"><code>replace(String other) -&gt; String</code></pre>

中身を入れ替える

```ruby
s.replace("new")
```

### String#reverse

<pre class="fmrb-sig"><code>reverse() -&gt; String</code></pre>

文字を逆の順にした文字列を返す

```ruby
"あいう".reverse  #=> "ういあ"
```

### String#reverse!

<pre class="fmrb-sig"><code>reverse!() -&gt; String</code></pre>

文字を逆の順にする (書き換える)

```ruby
s.reverse!
```

### String#rpartition

<pre class="fmrb-sig"><code>rpartition(String | <a href="../Regexp/">Regexp</a> separator) -&gt; <a href="../Array/">Array</a>[String]</code></pre>

最後の区切りで 3 つに分ける

```ruby
"a=b=c".rpartition("=")
#=> ["a=b", "=", "c"]
```

### String#scrub

<pre class="fmrb-sig"><code>scrub(?String replacement) -&gt; String</code></pre>

壊れたバイトを置き換えた文字列を返す

UTF-8 として読めないバイトを置き換える。省略すると U+FFFD。
```ruby
"a\xffb".scrub("?")  #=> "a?b"
```

### String#setbyte

<pre class="fmrb-sig"><code>setbyte(<a href="../Integer/">Integer</a> index, <a href="../Integer/">Integer</a> byte) -&gt; <a href="../Integer/">Integer</a></code></pre>

その位置のバイト値を書き換える

**Array#pack が無い**ので、バイト列は `"\x00" * n` を作ってここに書き込む。
```ruby
buf = "\x00" * 4
buf.setbyte(0, 0x12)
```

### String#include?

<pre class="fmrb-sig"><code>include?(String other) -&gt; bool</code></pre>

その文字列を含むかどうか

**実測 1.7ms**と重い。ループの中で毎回呼ばない。
```ruby
if s.include?("err")
```

### String#index

<pre class="fmrb-sig"><code>index(
  String | <a href="../Regexp/">Regexp</a> | <a href="../Integer/">Integer</a> substring_or_codepoint,
  ?<a href="../Integer/">Integer</a> offset
) -&gt; (<a href="../Integer/">Integer</a> | nil)</code></pre>

その文字列が最初に現れる位置を返す

**見つからなければ nil**。2 つめで探し始める位置を指せる。
```ruby
i = s.index("=")
j = s.index(",", i + 1)
k = s.index(/\d/)
```

### String#rindex

<pre class="fmrb-sig"><code>rindex(String | <a href="../Regexp/">Regexp</a> substring, ?<a href="../Integer/">Integer</a> offset) -&gt; (<a href="../Integer/">Integer</a> | nil)</code></pre>

後ろから探した位置を返す

**文字の位置**で返す (日本語は 1 文字が 1)。見つからなければ **nil**。
`offset` (省略すると末尾から) は探し始める文字の位置で、それより後ろは見ない。文字列か `Regexp` を受ける (Integer は使えない)。
```ruby
path.rindex("/")      #=> 8
path.rindex(".", 5)
```

### String#inspect

<pre class="fmrb-sig"><code>inspect() -&gt; String</code></pre>

中身が分かる形の文字列を返す

引用符と escape が付く。ログに出すときに使う。
```ruby
p s
```

### String#intern

<pre class="fmrb-sig"><code>intern() -&gt; <a href="../Symbol/">Symbol</a></code></pre>

シンボルに変える

`to_sym` と同じ。
```ruby
"name".intern  #=> :name
```

### String#length

<pre class="fmrb-sig"><code>length() -&gt; <a href="../Integer/">Integer</a></code></pre>

文字列の長さを返す

**UTF-8 の文字数**。バイト数が要るなら `bytesize`。
```ruby
"あい".length  #=> 2
```

### String#size

<pre class="fmrb-sig"><code>size() -&gt; <a href="../Integer/">Integer</a></code></pre>

文字列の長さを返す

`length` と同じ。
```ruby
s.size
```

### String#ljust

<pre class="fmrb-sig"><code>ljust(<a href="../Integer/">Integer</a> width, ?String padding) -&gt; String</code></pre>

指定の幅で左に寄せた文字列を返す

表を組むときに使う。**幅は文字数**なので、日本語混じりの見た目はそろわない。
```ruby
"id".ljust(8)
"id".ljust(8, ".")
```

### String#lstrip

<pre class="fmrb-sig"><code>lstrip() -&gt; String</code></pre>

先頭の空白を取り除いた文字列を返す

```ruby
"  a".lstrip  #=> "a"
```

### String#lstrip!

<pre class="fmrb-sig"><code>lstrip!() -&gt; (String | nil)</code></pre>

先頭の空白を自分から取り除く

**変わらなければ nil**。
```ruby
s.lstrip!
```

### String#ord

<pre class="fmrb-sig"><code>ord() -&gt; <a href="../Integer/">Integer</a></code></pre>

先頭の文字コードを返す

**先頭の 1 文字だけ**。
```ruby
"A".ord  #=> 65
```

### String#rjust

<pre class="fmrb-sig"><code>rjust(<a href="../Integer/">Integer</a> width, ?String padding) -&gt; String</code></pre>

指定の幅で右に寄せた文字列を返す

数を右にそろえるのに使う。
```ruby
n.to_s.rjust(4)
"7".rjust(3, "0")  #=> "007"
```

### String#rstrip

<pre class="fmrb-sig"><code>rstrip() -&gt; String</code></pre>

末尾の空白を取り除いた文字列を返す

```ruby
"a  ".rstrip  #=> "a"
```

### String#rstrip!

<pre class="fmrb-sig"><code>rstrip!() -&gt; (String | nil)</code></pre>

末尾の空白を自分から取り除く

**変わらなければ nil**。
```ruby
s.rstrip!
```

### String#slice

<pre class="fmrb-sig"><code>slice(
  untyped index_or_range,
  ?untyped length_or_group
) -&gt; (String | nil)</code></pre>

その位置の文字か部分文字列を返す

`[]` と同じ。
```ruby
s.slice(0, 3)
```

### String#slice!

<pre class="fmrb-sig"><code>slice!(
  untyped index_or_range,
  ?untyped length_or_group
) -&gt; (String | nil)</code></pre>

切り出して、その分を除く

位置は文字で数える。範囲の外なら nil。
```ruby
s = "abc".dup
s.slice!(1)  #=> "b"  (s は "ac")
```

### String#split

<pre class="fmrb-sig"><code>split(?String | <a href="../Regexp/">Regexp</a> separator, ?<a href="../Integer/">Integer</a> limit) -&gt; <a href="../Array/">Array</a>[String]</code></pre>

区切り文字で分けて配列にする

**引数なしだと空白で分ける**。3 つめの引数で分ける回数を抑えられる
(値を含む設定行を読むときに効く)。区切りは `Regexp` でもよい。
```ruby
"a,b,c".split(",")
"a, b;c".split(/[,;] */)
"k=a=b".split("=", 2)
```

### String#scan

<pre class="fmrb-sig"><code>scan(String | <a href="../Regexp/">Regexp</a> pattern) ?{ (untyped match) -&gt; untyped } -&gt; untyped</code></pre>

正規表現に一致した所を全部集める

組 `( )` があると、組の配列の配列になる。ブロックを渡すと一致ごとに呼び、自分を返す。
```ruby
"a1b22".scan(/\d+/)  #=> ["1", "22"]
"a=1,b=2".scan(/(\w)=(\d)/)
#=> [["a", "1"], ["b", "2"]]
```

### String#match

<pre class="fmrb-sig"><code>match(String | <a href="../Regexp/">Regexp</a> pattern, ?<a href="../Integer/">Integer</a> position) -&gt; (<a href="../MatchData/">MatchData</a> | nil)</code></pre>

正規表現に一致した所を返す

一致しなければ **nil**。2 つめで探し始める文字の位置を指せる。文字列を渡すと、正規表現として読む (`"a.c"` は `/a.c/`)。
```ruby
m = "k=12".match(/(\w+)=(\d+)/)
if m
  key = m[1]
end
```

### String#match?

<pre class="fmrb-sig"><code>match?(String | <a href="../Regexp/">Regexp</a> pattern, ?<a href="../Integer/">Integer</a> position) -&gt; bool</code></pre>

正規表現に一致するか

`match` と違い、`$~` や `Regexp.last_match` を変えない。
```ruby
if name.match?(/\.rb\z/)
```

### String#=~

<pre class="fmrb-sig"><code>=~(<a href="../Regexp/">Regexp</a> pattern) -&gt; (<a href="../Integer/">Integer</a> | nil)</code></pre>

正規表現に一致した位置を返す

文字の位置。一致しなければ **nil**。右は `Regexp` だけ (文字列は TypeError)。
```ruby
if line =~ /^(\w+):/
  key = $1
end
```

### String#squeeze

<pre class="fmrb-sig"><code>squeeze(?String characters) -&gt; String</code></pre>

続いた同じ文字を 1 つにまとめる

```ruby
"aaab  c".squeeze  #=> "ab c"
```

### String#squeeze!

<pre class="fmrb-sig"><code>squeeze!(?String characters) -&gt; (String | nil)</code></pre>

続いた同じ文字をまとめる (書き換える)

```ruby
s.squeeze!(" ")
```

### String#start_with?

<pre class="fmrb-sig"><code>start_with?(String | <a href="../Regexp/">Regexp</a> prefix) -&gt; bool</code></pre>

その文字列で始まるかどうか

```ruby
if line.start_with?("#")
```

### String#strip

<pre class="fmrb-sig"><code>strip() -&gt; String</code></pre>

前後の空白を取り除いた文字列を返す

設定ファイルを読むときに使う。
```ruby
key = parts[0].strip
```

### String#strip!

<pre class="fmrb-sig"><code>strip!() -&gt; (String | nil)</code></pre>

前後の空白を自分から取り除く

**変わらなければ nil**。
```ruby
s.strip!
```

### String#sub

<pre class="fmrb-sig"><code>sub(
  String | <a href="../Regexp/">Regexp</a> pattern,
  ?String | <a href="../Hash/">Hash</a>[String, String] replacement
) ?{ (String match) -&gt; untyped } -&gt; String</code></pre>

最初に一致した所を置き換えた文字列を返す

探すのは文字列か `Regexp`。置き換えは文字列かブロック (`gsub` と同じ)。
```ruby
"a-b-c".sub("-", "+")  #=> "a+b-c"
"a1b2".sub(/\d/, "#")  #=> "a#b2"
```

### String#sub!

<pre class="fmrb-sig"><code>sub!(
  String | <a href="../Regexp/">Regexp</a> pattern,
  ?String | <a href="../Hash/">Hash</a>[String, String] replacement
) ?{ (String match) -&gt; untyped } -&gt; (String | nil)</code></pre>

最初に一致した所を置き換える (書き換える)

```ruby
s.sub!(" ", "_")
```

### String#succ

<pre class="fmrb-sig"><code>succ() -&gt; String</code></pre>

次の文字列を返す (next と同じ)

```ruby
"az".succ  #=> "ba"
```

### String#succ!

<pre class="fmrb-sig"><code>succ!() -&gt; String</code></pre>

次の文字列にする (next! と同じ)

```ruby
s.succ!
```

### String#swapcase

<pre class="fmrb-sig"><code>swapcase() -&gt; String</code></pre>

大文字と小文字を入れ替えた文字列を返す

```ruby
"aB".swapcase  #=> "Ab"
```

### String#swapcase!

<pre class="fmrb-sig"><code>swapcase!() -&gt; (String | nil)</code></pre>

大文字と小文字を入れ替える (書き換える)

```ruby
s.swapcase!
```

### String#to_f

<pre class="fmrb-sig"><code>to_f() -&gt; <a href="../Float/">Float</a></code></pre>

小数に変える

**数で始まらなければ 0.0**。例外にはならない。
```ruby
"1.5".to_f  #=> 1.5
```

### String#to_i

<pre class="fmrb-sig"><code>to_i(?<a href="../Integer/">Integer</a> base) -&gt; <a href="../Integer/">Integer</a></code></pre>

整数に変える

**数で始まらなければ 0**。16 進を読むなら 16 を渡す。
```ruby
"12".to_i     #=> 12
"ff".to_i(16) #=> 255
```

### String#to_s

<pre class="fmrb-sig"><code>to_s() -&gt; String</code></pre>

自分自身を文字列として返す

自分がそのまま返る。
```ruby
s.to_s
```

### String#to_sym

<pre class="fmrb-sig"><code>to_sym() -&gt; <a href="../Symbol/">Symbol</a></code></pre>

シンボルに変える

**作ったシンボルは消えない**ので、外から来た文字列を次々に変えない。
```ruby
"name".to_sym  #=> :name
```

### String#tr

<pre class="fmrb-sig"><code>tr(String source, String replacement) -&gt; String</code></pre>

文字を置き換えた文字列を返す

**1 文字ずつ対応**して置き換える。文字列ごとの置換ではない。
```ruby
"a-b".tr("-", "_")  #=> "a_b"
```

### String#tr!

<pre class="fmrb-sig"><code>tr!(String source, String replacement) -&gt; (String | nil)</code></pre>

文字を自分の中で置き換える

**変わらなければ nil**。
```ruby
s.tr!("-", "_")
```

### String#tr_s

<pre class="fmrb-sig"><code>tr_s(String source, String replacement) -&gt; String</code></pre>

文字を置き換え、続いた結果をまとめる

```ruby
"aabb".tr_s("ab", "xy")  #=> "xy"
```

### String#tr_s!

<pre class="fmrb-sig"><code>tr_s!(String source, String replacement) -&gt; (String | nil)</code></pre>

tr_s を自分に施す

```ruby
s.tr_s!("ab", "xy")
```

### String#unpack

<pre class="fmrb-sig"><code>unpack(String template) -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

バイト列を書式で数の配列に戻す

書式は `Array#pack` と同じ (C・n・N・v・V・a・A など)。
```ruby
"AB".unpack("C*")  #=> [65, 66]
w, h = data.unpack("nn")
```

### String#unpack1

<pre class="fmrb-sig"><code>unpack1(String template) -&gt; untyped</code></pre>

書式で最初の 1 つだけ取り出す

```ruby
"\x01\x02".unpack1("n")  #=> 258
```

### String#upcase

<pre class="fmrb-sig"><code>upcase() -&gt; String</code></pre>

大文字にした文字列を返す

```ruby
"abc".upcase  #=> "ABC"
```

### String#upcase!

<pre class="fmrb-sig"><code>upcase!() -&gt; (String | nil)</code></pre>

自分自身を大文字にする

**変わらなければ nil**。
```ruby
s.upcase!
```

### String#upto

<pre class="fmrb-sig"><code>upto(String last, ?bool exclusive) { (String s) -&gt; untyped } -&gt; self</code></pre>

その文字列まで順にブロックを実行する

```ruby
"a".upto("c") { |s| p s }
```

---

*このページは fmruby-core の develop@90c2bb8f の API の型定義 (`sig/`) から自動で作っています。*
