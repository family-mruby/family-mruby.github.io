# NativeLib::LoadError

A library that cannot be opened

Inherits from: [`StandardError`](StandardError.md)

`message` has the reason: no file, made for another CPU or version,
broken, not enough PSRAM, not in this build, or a movable app.
```ruby
begin
  NativeLib.open(dir)
rescue NativeLib::LoadError => e
  puts e.message
end
```

---

*Generated from the API signatures (`sig/`) of fmruby-core develop@90c2bb8f.*
