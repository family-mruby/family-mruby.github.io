# NativeLib::LoadError

ライブラリを開けない

継承元: [`StandardError`](StandardError.md)

理由は `message` にある: ファイルが無い・別の CPU や別のバージョンの物・壊れている・PSRAM が足りない・このビルドでは使えない・movable のアプリ。
```ruby
begin
  NativeLib.open(dir)
rescue NativeLib::LoadError => e
  puts e.message
end
```

---

*このページは fmruby-core の develop@90c2bb8f の API の型定義 (`sig/`) から自動で作っています。*
