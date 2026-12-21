# FmrbUITabs

タブの並び

継承元: [`FmrbUI::Widget`](FmrbUI__Widget.md)

## インスタンスメソッド

### FmrbUITabs#value

<pre class="fmrb-sig"><code>value() -&gt; <a href="../Integer/">Integer</a></code></pre>

選んでいるタブの添字

```ruby
i = tabs.value
```

### FmrbUITabs#set_value

<pre class="fmrb-sig"><code>set_value(<a href="../Integer/">Integer</a> v) -&gt; bool</code></pre>

選ぶタブを外から変える

範囲の外は端に止めます。選びが変わったときだけ true を返します。
```ruby
tabs.set_value(2)
```

---

*このページは fmruby-core の develop@b8eca141 の API の型定義 (`sig/`) から自動で作っています。*
