# NativeLib

後から入れた C のライブラリ

PC で機械語にした C のライブラリ (`.fnl`) を、ファームを変えずに開いて呼ぶ。ふつうは gem の Ruby の中で使う (例: `quirc`)。作り方は
tools/native_lib/fnl.rb、C の書き方は sdk/c/fmrb_nlib.h。

コードは同じライブラリを開いたアプリの間で 1 つ。ライブラリが確保するメモリは、開いたアプリのプールから出て、`close` かアプリの終わりで返る。

**機械語なので、信頼できるファイルだけを置く**。まちがったライブラリは端末ごと止めうる。ブラウザ版では使えない (`NativeLib::LoadError`)。
```ruby
lib = NativeLib.open(
  "/home/lib/ruby/gems/x-1/native")
lib.call(:add, 1, 2)
lib.close
```

## クラスメソッド

### NativeLib.cpu

<pre class="fmrb-sig"><code>cpu() -&gt; <a href="../String/">String</a>?</code></pre>

この端末の CPU の名前

開くファイルの名前 (`esp32p4` など)。機械語を実行できないブラウザ版は nil。
```ruby
NativeLib.cpu  # => "esp32p4"
```

### NativeLib.open

<pre class="fmrb-sig"><code>open(<a href="../String/">String</a> dir) -&gt; NativeLib</code></pre>

この端末用のファイルを開く

中の `esp32p4.fnl`・`esp32s3.fnl`・`x86_64.fnl` から CPU に合う物を選ぶ。開けなければ `NativeLib::LoadError`。
```ruby
dir = File.dirname(__dir__)
lib = NativeLib.open("#{dir}/native")
```

## インスタンスメソッド

### NativeLib#call

<pre class="fmrb-sig"><code>call(<a href="../Symbol/">Symbol</a> name, *untyped args) -&gt; untyped</code></pre>

ライブラリの関数を呼ぶ

引数は 8 個まで。何を取り何を返すかは関数が決める (Integer・Float・
String・nil、ライブラリの物を指す番号)。数がちがう・無い関数は
ArgumentError、型がちがうと TypeError、ライブラリの失敗は
`NativeLib::Error`。終わるまでこのアプリは止まる。
```ruby
lib.call(:add, 40, 2)  # => 42
```

### NativeLib#close

<pre class="fmrb-sig"><code>close() -&gt; nil</code></pre>

閉じて、使ったメモリを返す

閉じなくても、使わなくなれば GC が、アプリが終われば OS が片付ける。
2 回呼んでもよい。
```ruby
lib.close
```

---

*このページは fmruby-core の develop@90c2bb8f の API の型定義 (`sig/`) から自動で作っています。*
