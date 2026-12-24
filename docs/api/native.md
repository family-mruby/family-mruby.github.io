# Numeric code as machine code (`# @native`)

On the Modern machines (ESP32-P4), methods you mark are turned into machine code by the machine itself
when the app starts **(since 3.8.0)**. There is no C compiler and no PC involved. The marks are
comments, so the same file runs as ordinary Ruby on Retro, in the simulator, in the browser and on Linux.

```ruby
class Ship
  # @rbs @x: Array[int32]
  # @rbs @vx: Array[int32]

  # @native
  #: (int32) -> void
  def step(n)
    i = 0
    while i < n
      @x[i] += @vx[i]
      i += 1
    end
  end
end
```

- Put `# @native` and a `#:` line with the types directly above `def`.
- Give the type of each instance variable the method uses with `# @rbs @name: type` in the class.
- A local variable takes its type from its first assignment: `int32` for an integer, `float32` for a Float.

## Types

| Type | |
|---|---|
| `int32` | The usual integer |
| `uint32` | 0 to 4,294,967,295, for hashes and random numbers |
| `int64` | As wide as mruby's integers; slower than `int32` |
| `float32` | Single precision. `Float` is refused |
| `bool` | |
| `Array[int32]`, `Array[int64]`, `Array[float32]`, `Array[bool]` | mruby's array, read and written in place |
| `String` | Bytes: `getbyte`, `setbyte` and `bytesize` only |
| `void` | For the result only; Ruby gets `nil` |

## Where it helps

It helps methods that spend their time in loops over integers, floats and arrays of them: casting the
rays of a maze, particles, an FFT, a filter.

It does not help:

- short methods of a few operations. The call costs as much as before, so they get no faster, or slower.
- work whose time goes into drawing, files, strings, hashes or blocks. A marked method cannot contain them.

The code is made at every start, so starting takes that much longer.

## Rules

- A value that does not fit its type raises; the answer never changes silently. Expressions are
  computed in 64 bits and checked when stored in a variable or an array.
- A method written in a way that cannot be compiled stays Ruby. The serial log at start says how many
  methods were made and why others were not (on a release firmware set
  [`uart_log`](../file_formats/system_conf.md#system) to `"all"` in `/etc/system_conf.toml`).
- What can be written is in
  [the language](https://github.com/family-mruby/mruby-pico-aot/blob/main/doc/language.md).

## Turning it off for one app

This line in `.app.toml` ignores the app's marks and runs everything as Ruby, to compare results:

```toml
native = "off"
```

## Related

- [mruby-pico-aot](https://github.com/family-mruby/mruby-pico-aot), the gem behind this, with its measurements
- [App settings](../file_formats/app_toml.md)
