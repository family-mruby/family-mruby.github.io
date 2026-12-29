# NativeLib::Error

ライブラリが返した失敗

継承元: [`StandardError`](StandardError.md)

`message` はライブラリの文 (メモリ不足の "no memory" など)。閉じた後の
`call` と、スタックが足りないときもこれになる。
```ruby
begin
  lib.call(:decode, gray, 320, 240)
rescue NativeLib::Error => e
  puts e.message
end
```

---

*このページは fmruby-core の develop@90c2bb8f の API の型定義 (`sig/`) から自動で作っています。*
