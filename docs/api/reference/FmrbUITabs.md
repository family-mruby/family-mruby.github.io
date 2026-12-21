# FmrbUITabs

A row of tabs

Inherits from: [`FmrbUI::Widget`](FmrbUI__Widget.md)

## Instance methods

### FmrbUITabs#value

<pre class="fmrb-sig"><code>value() -&gt; <a href="../Integer/">Integer</a></code></pre>

The chosen tab's index

```ruby
i = tabs.value
```

### FmrbUITabs#set_value

<pre class="fmrb-sig"><code>set_value(<a href="../Integer/">Integer</a> v) -&gt; bool</code></pre>

Choose a tab from the app

Kept to the ends. Returns true only when the choice changed.
```ruby
tabs.set_value(2)
```

---

*Generated from the API signatures (`sig/`) of fmruby-core develop@b8eca141.*
