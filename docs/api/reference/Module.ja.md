# Module

クラスとモジュールの操作

クラスとモジュール (Module) の操作。`Object.const_defined?(:X)` のようにクラスが受け手になる。実装は mruby 本体の src/class.c (const_defined?) と mruby-metaprog (remove_method)。

## インスタンスメソッド

### Module#alias_method

<pre class="fmrb-sig"><code>alias_method(<a href="../Symbol/">Symbol</a> new_name, <a href="../Symbol/">Symbol</a> old_name) -&gt; <a href="../Symbol/">Symbol</a></code></pre>

メソッドに別の名前を付ける

```ruby
alias_method :size, :length
```

### Module#ancestors

<pre class="fmrb-sig"><code>ancestors() -&gt; <a href="../Array/">Array</a>[untyped]</code></pre>

先祖のクラスとモジュールの一覧

```ruby
String.ancestors
```

### Module#class_eval

<pre class="fmrb-sig"><code>class_eval() { () -&gt; untyped } -&gt; untyped</code></pre>

クラスの中としてブロックを実行する

```ruby
Foo.class_eval { attr_reader :x }
```

### Module#const_defined?

<pre class="fmrb-sig"><code>const_defined?(<a href="../Symbol/">Symbol</a> | <a href="../String/">String</a> name, ?bool inherit) -&gt; bool</code></pre>

定数があるか調べる

name の定数があれば true。**未定義でも例外は出さず false** (gem が入っているかの確認に使う)。
name が定数の名前の形でない (小文字で始まるなど) ときは NameError。

`inherit` (省略すると true) が true なら、親のクラスや Object の定数も数える。
false なら、その受け手に直接ある定数だけ。
```ruby
if Object.const_defined?(:Digest)
  # Digest が使える
end
```

### Module#const_get

<pre class="fmrb-sig"><code>const_get(<a href="../Symbol/">Symbol</a> | <a href="../String/">String</a> name) -&gt; untyped</code></pre>

定数を名前で読む

```ruby
Object.const_get(:MyApp)
```

### Module#const_set

<pre class="fmrb-sig"><code>const_set(<a href="../Symbol/">Symbol</a> | <a href="../String/">String</a> name, untyped value) -&gt; untyped</code></pre>

定数を名前で決める

```ruby
Object.const_set(:MAX, 9)
```

### Module#constants

<pre class="fmrb-sig"><code>constants() -&gt; <a href="../Array/">Array</a>[<a href="../Symbol/">Symbol</a>]</code></pre>

定数の名前の一覧

```ruby
FmrbGfx.constants
```

### Module#define_method

<pre class="fmrb-sig"><code>define_method(<a href="../Symbol/">Symbol</a> name) { (*untyped arguments) -&gt; untyped } -&gt; <a href="../Symbol/">Symbol</a></code></pre>

名前とブロックでメソッドを作る

```ruby
define_method(:twice) { |x| x * 2 }
```

### Module#include?

<pre class="fmrb-sig"><code>include?(untyped mod) -&gt; bool</code></pre>

そのモジュールを取り込んでいるか

```ruby
Array.include?(Enumerable)  #=> true
```

### Module#instance_methods

<pre class="fmrb-sig"><code>instance_methods(?bool include_inherited) -&gt; <a href="../Array/">Array</a>[<a href="../Symbol/">Symbol</a>]</code></pre>

インスタンスのメソッドの名前の一覧

```ruby
Foo.instance_methods(false)
```

### Module#method_defined?

<pre class="fmrb-sig"><code>method_defined?(<a href="../Symbol/">Symbol</a> | <a href="../String/">String</a> name) -&gt; bool</code></pre>

そのメソッドがあるか

端末の Ruby に無いメソッドを、使う前に確かめるのに使える。
```ruby
Array.method_defined?(:sum)  #=> false
```

### Module#module_eval

<pre class="fmrb-sig"><code>module_eval() { () -&gt; untyped } -&gt; untyped</code></pre>

モジュールの中としてブロックを実行する

```ruby
M.module_eval { def hi = 1 }
```

### Module#remove_method

<pre class="fmrb-sig"><code>remove_method(*<a href="../Symbol/">Symbol</a> | <a href="../String/">String</a> names) -&gt; self</code></pre>

メソッドの定義を取り除く

**この受け手に直接定義したメソッドだけ**取り除ける。親から継承しているものは取り除けず、NameError ("method 'x' not defined in ...")。取り除くと、同じ名前のメソッドが親にあればそちらが呼ばれる。

名前は Symbol か String (ほかは TypeError)。複数を一度に渡せる。受け手 (self) を返す。凍結したクラスには FrozenError。
```ruby
self.class.remove_method(:draw_title)
```

### Module#undef_method

<pre class="fmrb-sig"><code>undef_method(*<a href="../Symbol/">Symbol</a> names) -&gt; self</code></pre>

メソッドを呼べなくする

```ruby
undef_method :old
```

---

*このページは fmruby-core の develop@5d436252 の API の型定義 (`sig/`) から自動で作っています。*
