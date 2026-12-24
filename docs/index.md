# Family mruby Documentation

<div align="center">
  <img src="/images/topimage.png" width="500" alt="Family mruby Logo">
</div>

## What Family mruby is

Family mruby is a windowed GUI operating system for microcontrollers, written in Ruby and C,
that runs applications written in Ruby.

It aims to be an environment where programming can be enjoyed on the machine itself, without
a PC: a keyboard, a mouse and a display are all it asks for.

It is built for microcontrollers, but the same system also runs in a browser tab ([Studio](getting_started/studio.md))
and as a single program on a Linux PC ([Linux](getting_started/linux.md)). No board needed: **[try it in your browser now](https://family-mruby.github.io/studio/)**.

<div align="center">
  <img src="/images/photo_editor_run.jpg" width="620" alt="The editor with flappy.app.rb open, and the game it started running in the next window">
  <br><em>The editor, and the app that came out of running that code</em>
</div>

[PicoRuby](https://github.com/picoruby/picoruby) runs on top of FreeRTOS. Ruby apps run at
the same time as FreeRTOS tasks, each with its own memory.

## Play in your browser

Click a picture, then click the "Click to start" screen once: Family mruby starts in the browser, gets
the game from the official App Store and opens it. The next time it is already there. All of them are written in Ruby, and the same games
install on the Modern machines from the App Store. Open them on a computer with a keyboard.

<table>
<tr>
<td align="center" width="50%"><a href="https://family-mruby.github.io/studio/?app=swing_adventure"><img src="/images/game_swing_adventure.png" width="340" alt="Swing Adventure"></a><br><strong><a href="https://family-mruby.github.io/studio/?app=swing_adventure">Swing Adventure</a></strong><br>A side-scrolling action game: swing through ruins on a rope<br><em>Left/right: run, Z: jump, X: rope</em></td>
<td align="center" width="50%"><a href="https://family-mruby.github.io/studio/?app=vector_wing"><img src="/images/game_vector_wing.png" width="340" alt="Vector Wing"></a><br><strong><a href="https://family-mruby.github.io/studio/?app=vector_wing">Vector Wing</a></strong><br>A wireframe 3D shooter<br><em>Arrows: move, Z: shoot, X: bomb</em></td>
</tr>
<tr>
<td align="center" width="50%"><a href="https://family-mruby.github.io/studio/?app=dungeon_tale"><img src="/images/game_dungeon_tale.png" width="340" alt="Dungeon Tale"></a><br><strong><a href="https://family-mruby.github.io/studio/?app=dungeon_tale">Dungeon Tale</a></strong> (in development)<br>A first-person dungeon RPG with a party of four<br><em>Arrows, Enter</em></td>
<td align="center" width="50%"><a href="https://family-mruby.github.io/studio/?app=nova_front"><img src="/images/game_nova_front.png" width="340" alt="Nova Front"></a><br><strong><a href="https://family-mruby.github.io/studio/?app=nova_front">Nova Front</a></strong> (in development)<br>A turn-based tactics game<br><em>Arrows, Enter</em></td>
</tr>
</table>

## Modern and Retro

|  | **Modern** | **Retro** |
|---|---|---|
| Hardware | [M5Stack Tab5](https://docs.m5stack.com/en/core/Tab5), [M5Stack CoreP4X](hardware.md#modern-m5stack-corep4x) | [narya-board](https://github.com/family-mruby/narya-board) (a board of our own) |
| Main chips | ESP32-P4 (dual-core RISC-V) + ESP32-C6 (an add-on, sold separately, on the CoreP4X) | ESP32-S3 + ESP32-WROVER |
| Screen | Tab5: the built-in 1280x720 IPS panel. CoreP4X: a 480x480 square panel (both MIPI-DSI) | NTSC composite out |
| Framebuffer | Tab5: 426 x 240, scaled 3x. CoreP4X: 480 x 480, shown 1:1 | 320 x 240 |
| Sound | Built-in speaker (and a headphone jack on the Tab5) | 3.5mm line out |
| Input | USB keyboard and mouse, capacitive touch (and the Tab5 Keyboard) | USB keyboard and mouse |
| Network | Wi-Fi and BLE through the on-board ESP32-C6 | The ESP32-S3's own Wi-Fi and BLE |
| Also | Drive the screen from a browser over Wi-Fi, one GROVE port | RCA video out, two GROVE ports, a battery-backed clock |

The Family mruby that ran on the Narya v3 board, with its NTSC output, is what we now call
Retro. Modern is defined as the variation that assumes a higher-resolution digital display,
and is meant to be used more seriously as a development environment. Today it runs on the
M5Stack Tab5 and the M5Stack CoreP4X; NARYA v4, a board of our own with HDMI out, is in development.

[Choose your hardware](getting_started/choose_hardware.md) has the details. Small headless boards (M5Stack StickS3, AtomS3R) join the others over
[Asterism](api/network.md#asterism-objects-and-topics-across-machines), the network on which
machines call each other's Ruby objects and pass running apps between them.

<div align="center">
  <img src="/images/photo_two_machines.jpg" width="700" alt="Retro on the left, Modern on the right, running the same OS">
  <br><em>Retro on the left (a Narya v3 board connected to a monitor), Modern on the right (an M5Stack Tab5)</em>
</div>

<div align="center">
  <a href="https://family-mruby.github.io/studio/"><img src="/images/photo_studio.jpg" width="700" alt="Family mruby in a browser: the editor with BlockGame's code open, and the game running in the next window"></a>
  <br><em>The browser version (<a href="https://family-mruby.github.io/studio/">Family mruby Web Studio</a>): nothing to install, the same desktop and apps</em>
</div>

## Demo Video

<iframe width="560" height="315" src="https://www.youtube.com/embed/9vkRaOoxJJI?si=3cVBhbfFsFDwEQny" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## Getting the hardware

Modern runs on a stock [M5Stack Tab5](https://docs.m5stack.com/en/core/Tab5). The Tab5
Keyboard is supported as well.

Retro needs a board of its own, sold on [BOOTH](https://booth.pm/ja/items/8128031). The
schematics, Gerber data and BOM are all public, so you can also build a compatible board
yourself.

## Repositories

- [Firmware](https://github.com/family-mruby/family-mruby)
- [Board Data](https://github.com/family-mruby/narya-board)
- [Firmware Installer](https://github.com/family-mruby/family-mruby-installer)
- [Asterism](https://github.com/ruby-asterism/asterism) (Ruby objects across machines, also a CRuby gem)

## Development Background

Long ago, BASIC was often the first programming language that children encountered. Despite
its limitations, there were products like Family BASIC, which allowed BASIC programming not
only on PCs but also on platforms such as the MSX or the Famicom (NES). Many programmers
discovered the joy of programming through these environments.

Today, development environments for most programming languages are freely available and
easily installable on PCs. However, because so much is possible, beginners often don't know
where to start. Even reaching the point where you can make something slightly beyond "Hello
World," such as a simple game, can require a surprisingly high setup cost.

Family mruby was born from the desire to create an environment where you can build small
games and other applications using a scripting language on a single microcontroller --
bringing back the joy of simple, immediate programming.
