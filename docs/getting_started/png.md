# One PNG File

The picture below is a PNG file of the Family mruby screen. Rename it to `.html` and open it in a browser, and Family mruby starts.

<p align="center">
  <img src="/png/family_mruby.png" width="852" alt="The Family mruby desktop">
</p>

<p align="center">
  <a class="md-button md-button--primary" href="/png/family_mruby.png" download="family_mruby.png">Download the PNG (5.5 MB)</a>
</p>

## Starting it

1. Download the PNG.
2. Rename `family_mruby.png` to `family_mruby.html`.
3. Open it in a browser. It needs no server.

The keyboard and the mouse work.

## What works and what does not

- There is no sound and no network. [Studio](studio.md) has both.
- Files in `/home` are kept in the browser (IndexedDB). Some browser settings do not allow it.
- It has been started in Chrome, Edge and Firefox on Windows and in Chromium on Linux. Safari and phones have not been tried.
- Most social networks compress a posted picture again, which removes the data it starts from. Send the original file.

## How it is made

A PNG has places (chunks) for data that is not part of the picture. The HTML, Family mruby as WebAssembly and the apps are in them. A picture viewer skips that data, and a browser reads it as HTML.

[Dope OS](https://os.allar.lol/) starts Linux in the same way.

The source is in `edge/png/` of [fmruby-core](https://github.com/family-mruby/fmruby-core), under GPL-3.0. The licenses of the libraries and assets it uses are behind the Licenses link below the running screen.
