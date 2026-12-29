# NativeLib::Error

A failure that the library reported

Inherits from: [`StandardError`](StandardError.md)

`message` is the library's text (such as "no memory"). A `call` after
`close`, and one with too little stack, raise it too.
```ruby
begin
  lib.call(:decode, gray, 320, 240)
rescue NativeLib::Error => e
  puts e.message
end
```

---

*Generated from the API signatures (`sig/`) of fmruby-core develop@90c2bb8f.*
