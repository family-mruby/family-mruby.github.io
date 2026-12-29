# 他の言語

Family mruby は Ruby を中心に作られています。Ruby のほかに、MicroPython、BASIC、Lua の
アプリも動きます。

`.py` や `.bas` のアプリも、Ruby のアプリと並んでランチャーに出て、同じように起動します。
違う言語のアプリを同時に動かせます。

<div align="center">
  <img src="/images/tab5_three_vms.png" width="620" alt="1 つのデスクトップに 3 つのウィンドウ。Ruby、Lua、Python のデモが同時に動いている">
  <br><em>VM が 3 つ同時に動いているところ。Ruby、Lua、MicroPython が、それぞれ別のウィンドウと別のヒープで動きます</em>
</div>

| 拡張子 | 実行系 | 備考 |
|---|---|---|
| `.rb` | PicoRuby | 中心となる言語。[API リファレンス](../api/index.md) のすべてが使えます |
| `.py` | MicroPython | Ruby と同じアプリの枠組み。ウィンドウ・描画・スプライト・音。同時に動かせるのは 1 本 |
| `.bas` | FMRuby BASIC | Family BASIC 互換。専用のテキスト画面とスプライトを持ちます |
| `.lua` | Lua 5.4 | 関数 `on_create` / `on_update` / `on_event` とグローバルの `gfx`。ウィンドウとループは本体が持ちます |
| `.wasm` | WAMR | C・TinyGo・Rust・Zig で書き、パソコンで WebAssembly にコンパイルしたアプリ。ESP32-S3 の基板では動きません。[WebAssembly のアプリ](wasm.md) を参照 **(3.1.0 から)** |

アプリから呼べる関数は、ファームウェアの型定義の 1 か所で定義し、各言語の側はそこから生成しています。
そのため Ruby・Lua・MicroPython・WebAssembly の各言語で、名前も引数の順も同じです
(どれも `draw_text(x, y, text, color)`)。Ruby の Symbol、キーワード引数、`?` で終わるメソッドは、
それぞれの言語の書き方になります (BASIC は独自の命令のままです)。

## どれを使うか

- **Ruby**: API を一通り使いたいとき (ネットワーク、MIDI、スプライト、周辺機器)。
  システムはこの言語を中心に設計されています
- **MicroPython**: Python に慣れているとき。標準ライブラリの一部は
  入っていません。同時に動かせるのは 1 本です
- **BASIC**: Family BASIC のように書きたいとき。当時の雑誌の投稿作品を打ち込むとき
- **Lua**: 小さくて速いスクリプトを書きたいとき
- **C・TinyGo・Rust・Zig**: これらの言語で書いてパソコンでコンパイルしたいとき。
  [WebAssembly のアプリ](wasm.md) を参照してください。ESP32-S3 の基板では動きません

## 関連

- [MicroPython](micropython.md)・[Lua](lua.md)・[FMRuby BASIC](basic.md) — 言語ごとのページ
- [標準アプリ](../getting_started/default_apps.md) — 各言語の見本
- [WebAssembly のアプリ](wasm.md) — C・TinyGo・Rust・Zig
- [アプリ設定ファイル (.toml)](../file_formats/app_toml.md)
- [API リファレンス](../api/index.md) — 他の言語の API の元になっている Ruby の API
