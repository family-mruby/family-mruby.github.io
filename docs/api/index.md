# API Reference Overview

Lists all public Ruby APIs provided by Family mruby. Click each API name to jump to its detail page.

!!! note "How to read this reference"
    **The API is the same on both machines.** An app written for one runs on the other.

    Where these pages say "the graphics side", they mean whichever part of the hardware turns
    your drawing commands into a picture: on Retro that is a second chip across a UART
    link, and on Modern it is the same ESP32-P4 your code is running on. The calls are
    identical; only the cost differs, and Modern is the cheaper of the two.

    A handful of things exist on one machine only — NTSC output adjustment on Retro, touch on
    Modern. Those are marked where they appear. See
    [Choose your hardware](../getting_started/choose_hardware.md) for the full list.

## Quick Reference

### Application

| Class / Module | Role | Details |
|---|---|---|
| `FmrbApp` | Application base class. Lifecycle, window, messaging | [Application](fmrb_app.md) |
| `FmrbGfx` | Shape and text drawing (`@gfx`) | [Drawing](fmrb_gfx.md) |
| `SpriteImage` / `SpriteInstance` / `GfxBlock` | Sprites | [Sprites](sprite.md) |
| `FmrbUI` | Buttons, toggles, steppers and the rest, for an app that draws its own window | [UI Widgets](ui.md) |
| `TileSheet` / `TileMap` | Tile map rendering, from a packed `.map.bin` or fmrb_map JSON | [Tile Maps](tilemap.md) |
| `# @native` | Marks a numeric method to become machine code (Modern) | [Machine code](native.md) |
| gems, `config.ru` | Install CRuby gems, serve Web apps (Modern) | [Gems and Web apps](web_apps.md) |
| `P5` | Processing/p5.js-style drawing DSL | [Processing-style Drawing](p5.md) |
| `FmrbAudio` | BGM, sound effects, tone synthesis, WAV playback and the microphone (`@audio`) | [Sound](audio.md) |
| `MIDI::Device` / `FmrbMidi` | MIDI out, to the built-in APU or an external instrument | [MIDI](midi.md) |
| `FmrbSystem` | Changing the machine's settings: clock, reboot, power, volume, Wi-Fi, BLE (for the desktop and settings apps) | [Application](fmrb_app.md#system-settings-fmrbsystem) |
| Pub/Sub (`subscribe` / `publish`) | Inter-app messaging | [Inter-App Messaging](pubsub.md) |

### Files and Data

| Class / Module | Role | Details |
|---|---|---|
| `IO` / `File` / `Dir` | File and directory operations | [Files & I/O](filesystem.md) |
| `FmrbFile` | A whole file read or written by its path, the same in every app language | [Files & I/O](filesystem.md#whole-files-by-path-fmrbfile) |
| `Log` | Logging | [Logging](log.md) |
| `Net::HTTP` / WebSocket / TLS | Talking to the network | [Network](network.md) |
| `FmrbAsterism::Link` / `Asterism::Connection` | Objects and topics shared with other machines over Asterism | [Network](network.md#asterism-objects-and-topics-across-machines) |
| `JSON` | JSON parsing and generation | [Utilities](utilities.md#json) |
| `MessagePack` | Binary serialization | [Utilities](utilities.md#messagepack) |
| `BMP332` | RGB332 BMP image parsing | [Utilities](utilities.md#bmp332) |
| `Fmrb::Fft` | Fast Fourier transform, engine chosen at run time | [Utilities](utilities.md#fmrbfft) |

### Hardware and System

| Class / Module | Role | Details |
|---|---|---|
| `GPIO` | Digital I/O | [Hardware Control](peripherals.md#gpio) |
| `I2C` | I2C communication | [Hardware Control](peripherals.md#i2c) |
| `RMT` | RMT (infrared, WS2812B, etc.) | [Hardware Control](peripherals.md#rmt) |
| `BMI270` | Six-axis sensor (Modern) | [Hardware Control](peripherals.md#six-axis-sensor-bmi270-modern-only) |
| `RX8900` / `RX8130` | Battery-backed real-time clock | [Hardware Control](peripherals.md#real-time-clock-rx8900--rx8130) |
| `FmrbConst` | System constants (version, theme colors, PROC_ID, etc.) | [Constants & System Info](const.md) |
| `FmrbHw` | Pin usage queries | [Constants & System Info](const.md#fmrbhw) |
| `Task` | Task control | [Tasks & Timing](system.md#task) |
| `Machine` | System control (clock, delay, reset, etc.) | [Tasks & Timing](system.md#machine) |

## Cross-Method Index

### `FmrbApp` (Lifecycle, Window, Messaging)

| Method | Summary |
|---|---|
| `initialize` | Framework initialization (prepares `@gfx`, `@user_area_width` / `@user_area_height`, etc.). The runtime makes the app after reading its file |
| `on_create` | Called once when the app starts (initialization logic) |
| `on_update` | Called every frame (return value = wait time in ms until next call) |
| `on_event(ev)` | Called on keyboard / mouse / gamepad / HID input |
| `on_suspend` / `on_resume` | Called when switching to/from a fullscreen app |
| `on_destroy` | Called once when the app exits |
| `on_checkpoint` / `on_restore` / `on_checkpoint_refused(reason)` | A movable app written to an image, carrying on from one, or refused |
| `start` / `stop` / `destroy` | Execution control |
| `subscribe(topic)` / `unsubscribe(topic)` / `publish(topic, data)` | Pub/Sub |
| `send_message(dest_pid, msg_type, data)` | Direct message sending |
| `set_window_position(x, y)` | Window position |
| `clear_user_area` / `draw_window_frame` | Wipe the area (and redraw the frame) / redraw the frame |
| `window_gfx` | Draw with the window's top-left as (0, 0), outside the area |
| `set_timer(ms) { }` / `clear_timer(id)` | One-shot timer |
| `checkpoint` / `move_to(node_id)` | Write this app to an image / move it to another machine |
| `request_fullscreen(on)` / `toggle_fullscreen` | Switch between windowed and fullscreen |
| `wheel_rows(ev)` / `wheel_notches(ev)` | Read a wheel event |
| `theme_bg` / `theme_fg` / `theme_accent` / `theme_border` / `theme_fg_light` | The system colours |
| `on_quit_request` | Asked before Ctrl+Q closes the app |
| `request_early_update` | End the current wait now |
| `request_file_select(mode)` | File selection dialog |
| `request_reload` | Reload the app |
| `ev_ctrl?(ev)` / `ev_shift?(ev)` / `ev_alt?(ev)` | Modifier key checks |

### `FmrbGfx` (Drawing)

| Method | Summary |
|---|---|
| `clear(color)` / `present` | Clear / commit frame |
| `set_pixel(x, y, color)` | Draw a single pixel |
| `draw_line(x1, y1, x2, y2, color)` | Line |
| `draw_rect` / `fill_rect(x, y, w, h, color)` | Rectangle |
| `draw_round_rect` / `fill_round_rect(x, y, w, h, r, color)` | Rounded rectangle |
| `draw_circle` / `fill_circle(x, y, r, color)` | Circle |
| `draw_ellipse` / `fill_ellipse(x, y, rx, ry, color)` | Ellipse |
| `draw_triangle` / `fill_triangle(x0,y0,x1,y1,x2,y2,color)` | Triangle |
| `draw_arc` / `fill_arc(x, y, r0, r1, ang0, ang1, color)` | Arc |
| `draw_lines(coords, colors)` | Many lines in one call |
| `draw_mesh` / `draw_lines3d` | [3D lines](fmrb_gfx.md#many-lines-at-once-and-3d-shapes) |
| `blend_rect(x, y, w, h, color, mode:)` | Semi-transparent rectangle (mode: 0=ADD, 1=XOR) |
| `set_text_size(size)` | Text size (1 to 4) |
| `draw_text(x, y, text, color [, bg_color])` | Text drawing |
| `FmrbGfx.hsv_to_rgb(h, s, v)` | Color conversion |
| `FmrbGfx.rgb_to_332(r, g, b)` | 24-bit to RGB332 |
| `set_output_level(0..255)` / `set_chroma_level(0..255)` | NTSC output adjustment (Retro only) |

Color constants: `BLACK 0x00 / WHITE 0xFF / RED 0xE0 / GREEN 0x1C / BLUE 0x03 / YELLOW 0xFC / CYAN 0x1F / MAGENTA 0xE3 / GRAY 0x6D`

### `SpriteImage` / `SpriteInstance` / `GfxBlock`

| Class | Key Methods |
|---|---|
| `SpriteImage` | `new(gfx, w, h, trans_color, use_trans:)` / `load_bmp(path)` / `set_target` / `reset_target` / `destroy` |
| `SpriteInstance` | `new(gfx, frame_images, x, y, z_order)` / `move(x, y)` / `visible=` / `frame=` / `destroy` |
| `GfxBlock` | `new(gfx, kwargs) { |r, kwargs| ... }` / `draw(**kwargs)` / `destroy` |

### `FmrbAudio` (`@audio`)

| Method | Summary |
|---|---|
| `play(path, track: 0)` | Play a file |
| `stop` / `pause` / `resume` | Playback control |
| `load_fmsq(slot_id, binary)` | Load FMSQ into a slot |
| `play_slot(slot_id)` | Play a slot |
| `note_on(channel, freq, volume=10, duty=2, sweep=0)` | Tone synthesis |
| `note_off(channel)` | Stop tone |

### Pub/Sub

`subscribe(topic)` / `unsubscribe(topic)` / `publish(topic, data=nil)` / `send_message(dest_pid, msg_type, data)`

Messages are received via `_handle_system_control(msg)` through `on_control(msg)`, not `on_event`. See [Inter-App Messaging](pubsub.md) for details.

### `IO` / `File` / `Dir`

`File.open(path, mode, &block)`, `File.exist?` / `file?` / `directory?` / `size` / `delete`, `Dir.open(path)` / `Dir.read` / `Dir.mkdir`, etc.

`FmrbFile.read(path)` / `write(path, data)` / `append` / `exist?` / `size` / `delete` / `mkdir` / `list(dir)` read and write whole files by path.

### `Log`

`Log.error(msg)` / `Log.warn(msg)` / `Log.info(msg)` / `Log.debug(msg)` (or shorthand `e` / `w` / `i` / `d`; two-argument form allows specifying a tag)

### `GPIO` / `I2C` / `RMT`

| API | Signature |
|---|---|
| `GPIO.new(pin, flags)` | `flags` = OR combination of `GPIO::IN`, `GPIO::OUT`, `GPIO::PULL_UP`, etc. |
| `I2C.new(unit:, frequency: 100_000, sda_pin:, scl_pin:, timeout: 500)` | `unit:` is e.g. `"ESP32_I2C0"` |
| `RMT.new(pin, t0h_ns:, t0l_ns:, t1h_ns:, t1l_ns:, reset_ns:)` | NRZ encoding timing |

### `FmrbConst` / `FmrbHw`

Key constants: `PLATFORM`, `PROC_ID_KERNEL`, etc., `MSG_TYPE_*`, `OS_VERSION`, `MAC_ADDRESS`, `THEME_*`.
`FmrbHw.pin_status(pin)` / `pin_available?(pin)` / `pin_status_all` / `pin_count`.

### `Task` / `Machine`

`Task.pass`, `Machine.delay_ms(ms)`, `Machine.uptime_us`, `Machine.set_hwclock(epoch)`, `Machine._reboot`.

!!! warning
    `sleep` (Kernel) may stall when used outside `_spin` because tick does not advance. Use `Machine.delay_ms` for short waits (see [Limitations](../limitations.md)).

## Key Instance Variables (when inheriting `FmrbApp`)

| Variable | Description |
|---|---|
| `@gfx` | `FmrbGfx` instance |
| `name` | App display name (from `.toml` `app_screen_name`) |
| `platform` | `:esp32` / `:linux` |
| `running?` | `true` while the app is running |
| `fullscreen?` | Whether the app is in fullscreen mode |
| `@window_width` / `@window_height` | Overall window size |
| `@user_area_width` / `@user_area_height` | Size of the app's area. `@gfx` and mouse events take its top-left as (0, 0) |
| `@pos_x` / `@pos_y` | Top-left coordinates of the window (screen coordinate system). Changes when the window is moved |

In fullscreen, `(@pos_x, @pos_y)` is `(0, 0)`, pointing at the top-left of the screen.
The base class keeps its own state in `@_`-prefixed variables, so what an app assigns is
its own — see [FmrbApp](fmrb_app.md#what-the-app-can-read).

## Coordinate System and Color Format

- Coordinate system: origin at the top-left (0, 0) of the app's area (inside the frame of a framed window, the window or screen otherwise), X increases rightward, Y increases downward
- Color: RGB332 (8-bit, R:3 G:3 B:2). Use constants like `FmrbGfx::WHITE` or generate with `FmrbGfx.rgb_to_332(r, g, b)`

## Drawing Flow

```
Drawing commands (fill_rect, etc.)
  | Accumulated in buffer
@gfx.present
  | Applied to screen
```

!!! warning "Nothing appears until `present` is called"
    Drawing methods are not displayed on screen until `@gfx.present` is called. Sprite operations such as `SpriteInstance#move` are also composited at the `present` timing.

<!-- BEGIN class reference links (generated by fmruby-core tools/ti/gen_site.rb; do not edit) -->
**Class reference:** [every class](reference/index.md)
<!-- END class reference links -->
