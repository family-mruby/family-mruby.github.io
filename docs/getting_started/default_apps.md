# Default Apps

Open the Launcher from the system menu (or press `L` on the desktop) and double-click an
icon. Tabs under its title bar pick what the grid shows — Games, Tools, Langs,
Store (the apps you installed) and others — and every tab ends with **+ Store**, which
opens the App Store.

From 3.5.2 a board's image carries a smaller set, the apps a first look needs. The apps
marked **(App Store)** below are not in the board images: install them from the App Store.
[Studio](studio.md), the Linux program and the simulator still carry them.

<div align="center">
  <img src="/images/tab5_launcher.png" width="600" alt="The launcher">
</div>

!!! tip "The list is built at boot"
    The launcher scans for apps once, when the desktop starts. After you add a file,
    press the **Reload** button in the launcher's title bar (or `F5`) to rescan.

A few apps also sit on the desktop itself as icons — see
[The Desktop](desktop.md#icons-on-the-desktop).

Apps live under `/app`, grouped into directories. What follows is grouped the same way.
The samples, sprites, sounds and slide decks they read live under `/usr/share`; anything
you write belongs in [`/home`](../api/filesystem.md#home-is-yours).

## Always there

The grid opens with two the firmware carries itself — Shell and Editor — and the App Store,
also in the firmware, opens from **+ Store**. The rest are the system's own apps, reachable from the system menu or by
pressing a letter on the desktop.

| App | Key | What it does |
|---|---|---|
| Launcher | `L` | The app grid |
| Shell | `S` | A command line ([its commands](shell.md)) |
| Editor | `E` | Write, run (`F5`) and debug your code |
| [App Store](#the-app-store) | | Fetches published apps and installs them |
| File Manager | | Browse the flash filesystem. Copies and pastes files, and folders with everything in them (folders since 3.8.0) |
| Log Viewer | | The system log |
| Monitor | | Running tasks, memory and services, and the WebAssembly runtime on its WASM page |
| HID Inspector | `I` | Works out the report layout of a misbehaving USB mouse and writes it to [`/etc/hid_devices.toml`](../file_formats/hid_devices.md) |
| NSF Player | `N` | The music player, close enough to hand to want a key of its own |

On Modern a service host also runs in the background, holding the resident
[services](../file_formats/services.md). It has no window; the Monitor lists it.

## The App Store

The tabs at the top switch what it shows:

| Tab | |
|---|---|
| Find | The apps and gems that can be installed |
| Installed | What is installed |
| Lists | The lists it reads. Add your own by URL beside the official one |

Choose an app, and its description appears below with **Install**, **Update** and **Remove**. With a microSD
card in, `to:` picks the card or the machine's own storage. Apps go to `/mnt/sd/app/usr` on the card and
`/app/usr` on the machine. [Gems](../api/web_apps.md) install from here too.

## Ruby demos — `/app/demo`

| App | What it shows |
|---|---|
| PicoRuby demo | Every drawing, font, sprite, sound and P5 feature the Ruby app framework has, one page at a time. The one to read before writing your own |
| Kamon | Generates Japanese family crests from five motifs with rotational symmetry **(App Store)** |
| Piano | One octave of the sound chip, played from the keyboard, with the channel and the sweep on a panel **(App Store)** |
| Weather | Fetches a forecast over HTTPS and draws it — the [network API](../api/network.md) end to end **(App Store)** |
| MIDI APU | Plays the built-in sound chip through the [MIDI](../api/midi.md) layer, switchable to an external instrument **(App Store)** |
| MML | The same tune on the APU or an external instrument, written as MML text and loaded from a file |
| PubDemo / SubDemo | A publisher and a subscriber, to run together |
| LED Matrix | Drives a WS2812B matrix from the GROVE port **(App Store)** |
| I2C Kbd | Reads an I2C keyboard **(App Store)** |
| Avatar | Moku, a small mascot in a [frameless window](../file_formats/app_toml.md#frameless-windows) that lives on the desktop. Drag it anywhere; clicks on its see-through parts go to what is behind |

## Python — `/app/python`

| App | |
|---|---|
| Python demo | The twin of the PicoRuby demo, written in MicroPython: the same pages, the same framework |
| PyBench | What fits in one frame of a Python app — the three costs that decide how a game is written. Not in the board images |

## BASIC — `/app/basic`

Programs in [FMRuby BASIC](../languages/basic.md), runnable and readable:

| App | |
|---|---|
| BASIC Tour | A menu-driven tour of the language: text and colour, pictures, sprites, sound, keys, numbers and strings, each item showing the statements it used |
| Shoot | A shooting game **(App Store)** |
| Maze | |
| Music | `PLAY` and `BEEP` **(App Store)** |

## Lua — `/app/lua`

| App | |
|---|---|
| Lua app demo | The app framework from Lua |

## WebAssembly — `/app/tinygo`, `/app/rust`, `/app/zig`, `/app/c`

[WebAssembly apps](../languages/wasm.md), on the ESP32-P4 boards, the Linux program, the simulator
and Studio **(from 3.1.0)**:

| App | |
|---|---|
| TinyGo tour, Rust tour, Zig tour, C tour | The same app in four languages, ten pages: hello, then the main functions page by page — shapes, Japanese text, a picture, sprites and tiles, sound and a tune, files, input, the clocks, the clipboard |

## Games — `/app/game`

| App | |
|---|---|
| RPG Demo | A tile world with smooth scrolling, collisions, BGM and sound effects **(App Store)** |
| Raycaster | A Wolfenstein-style first-person demo. Keyboard or gamepad **(App Store)** |
| BlockGame | With BGM and sound effects |
| Shooter | Sprites, a diving formation, and a boss between the waves **(App Store)** |
| Flappy Demo | The one-button game, with scenery behind it |
| Breakout.py | The Python sample game: sprites, tiles, Japanese text, a tune on the main sound chip and effects on the other |
| Robo Explorer | A maze you cannot play directly. The robot takes no keys — it publishes its state and obeys commands that arrive over [pub/sub](../api/pubsub.md) **(App Store)** |
| Robo Pilot | The pilot that drives it. The part you write is `my_pilot.rb`: it gets the keys, a `think` call five times a second, and every result. There is a Python pilot too **(App Store)** |
| Hide Jong | A riichi mahjong table, up to four players with CPUs in the other seats. Needs a game host ([asterism-games](https://github.com/ruby-asterism/asterism-games)) on the same Asterism network **(App Store)** |
| Othello (table) | An othello table on the same game host: two seats and spectators **(App Store)** |
| Board | A drawing board everyone at the table draws on together, on the same game host **(App Store)** |

<div align="center">
  <img src="/images/tab5_rpg_demo.png" width="600" alt="The RPG demo running on a Tab5">
</div>

<div align="center">
  <img src="/images/robo_explorer.png" width="620" alt="Two windows: the maze with the robot on the left, the robot's own first-person view on the right">
  <br><em>Robo Explorer and the pilot that drives it, talking over pub/sub</em>
</div>

## Tools — `/app/tool`

| App | What it does |
|---|---|
| SMF Player | Plays standard MIDI files, with a file list. Songs are in `/usr/share/sounds/midi` **(App Store)** |
| NSF Player | Plays NSF (Famicom sound) files from `/usr/share/sounds/nsf` |
| Sprite Editor | Edits a 16x16 RGB332 tile sheet: load a BMP, pick a tile, edit pixels, save back |
| PicoRabbit+ | Presents a slide deck written in Markdown, fullscreen. It opens on a list of every deck it can find — yours under `/home/slides`, the samples under `/usr/share/samples/slides`, and the SD card — and can write a deck out as one picture per slide |
| GPIO Viewer | Live pin status for every GPIO, colour-coded by what is using it |
| Receiving | Whether this machine accepts files and apps sent from other machines over Asterism, and from whom |
| Welcome | The startup app of the headless boards (StickS3, AtomS3R): the version, the Wi-Fi state and address, and how to go on. Not in the launcher; it opens on the desktop too if you start it by path |

<div align="center">
  <img src="/images/picorabbit.png" width="620" alt="A slide presented fullscreen, with a rabbit and a turtle on a track along the bottom and the slide number at the right">
  <br><em>PicoRabbit presenting one of the bundled decks</em>
</div>

## Modern only — `/app/modern`

Apps that need hardware only a Modern machine has. They are hidden from the launcher on
Retro.

| App | |
|---|---|
| VideoPlay | Plays a Motion JPEG file in a window, picked with the file selector (the SD card is under `/mnt/sd`) **(App Store)** |
| Mic Spectrum | What the microphone hears, as a bar graph. The whole chain is on the machine: the microphone samples, the FFT transforms, the graphics draw. Nothing is recorded and nothing leaves the device **(App Store)** |
| IMU | The six-axis sensor as a bubble level, with the raw values beside it **(App Store)** |

## Web apps — `/app/web`

Samples of [Web apps](../api/web_apps.md) written as a `config.ru`: hello, `use` and `map`, static files and
TODO. The launcher does not list them on Retro **(since 3.7.0)**.

## Test and diagnostic apps

`/app/debug` and `/app/test` hold apps that exist to exercise or break something on purpose
— an app that raises, one that fails to compile, one that saturates the input queue, MIDI
timing benchmarks, an NTSC colour chart, a network check, SD card and tile-map checks. They
are hidden from the launcher on every machine. `/app/debug` is in the simulator, Studio and
the Linux program; the board images leave it out, and the regression tools send what they need
over Wi-Fi. Run one from the editor or the shell when a device misbehaves. `/app/test` is in the simulator, the
development browser build and a checkout of the repository only: no board image carries it any
more, and the release images and the public browser build leave it out. The regression
tools send the test apps they need to a board over Wi-Fi and take them away afterwards.

StackChan, StackChan Remote, Body Sound and Walk Scroller left the system in 3.5.2 and live
in the App Store only (StackChan and StackChan Remote as apps in development, listed when
**Dev apps in Store** is on in Config's System page).

## Machine-specific apps

Most apps run on both machines. A few depend on hardware only one of them has:

| App | Note |
|---|---|
| Mic Spectrum, IMU, VideoPlay | Modern only — the microphone, the six-axis sensor |
| NTSC Test | Retro only — it adjusts the composite video output |
| The WebAssembly apps | Not on Retro (ESP32-S3) |
| Weather, Net Test | Need Wi-Fi configured. See [Network](../api/network.md) |
| LED Matrix, I2C Kbd | Need something wired to the GROVE port |

## Related

- [Hello World](hello_world.md) — write your own
- [App Config (.app.toml)](../file_formats/app_toml.md) — how an app gets into the launcher
- [File Associations](../file_formats/associations.md) — which app opens which file
