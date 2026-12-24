# API リファレンス 一覧

Family mruby が提供する Ruby 公開 API をすべて一覧します。各 API 名から詳細ページへ飛べます。

!!! note "この文書の読み方"
    API は両機種で同じです。片方向けに書いたアプリは、もう片方でもそのまま動きます。

    この文書で「グラフィックス側」と書いているのは、描画命令を実際の絵に変える部分のことです。
    **Retro** ではそれが UART の先にある別のチップで、Modern ではコードが動いているのと
    同じ ESP32-P4 です。呼び方は同じで、違うのは費用だけです (Modern のほうが安く済みます)。

    片方の機種にしか無いものもいくつかあります (Retro の NTSC 出力調整、Modern のタッチ)。
    それぞれの箇所にアノテーションを付けてあります。一覧は
    [機種の選択](../getting_started/choose_hardware.md) を参照してください。

## 早見表

### アプリケーション

| クラス / モジュール | 役割 | 詳細 |
|---|---|---|
| `FmrbApp` | アプリ基底クラス。ライフサイクル、ウィンドウ、メッセージング | [アプリ](fmrb_app.md) |
| `FmrbGfx` | 図形・テキスト描画（`@gfx`） | [描画](fmrb_gfx.md) |
| `SpriteImage` / `SpriteInstance` / `GfxBlock` | スプライト | [スプライト](sprite.md) |
| `FmrbUI` | ボタン・切替・数値入力など。自分でウィンドウを描くアプリ向け | [UI 部品](ui.md) |
| `TileSheet` / `TileMap` | タイルマップ描画。`.map.bin` か fmrb_map JSON から読む | [タイルマップ](tilemap.md) |
| `# @native` | 数値計算のメソッドを機械語にする印 (Modern) | [数値計算を機械語にする](native.md) |
| gem・`config.ru` | CRuby の gem を入れる、Web アプリを配る (Modern) | [gem と Web アプリ](web_apps.md) |
| `P5` | Processing/p5.js 風の描画 DSL | [Processing 風の描画](p5.md) |
| `FmrbAudio` | BGM・効果音・音声合成・WAV 再生・マイク（`@audio`） | [音声](audio.md) |
| `MIDI::Device` / `FmrbMidi` | MIDI 出力。内蔵 APU にも外部音源にも | [MIDI](midi.md) |
| `FmrbSystem` | 本体の設定を変える: 時計・再起動・電源・音量・WiFi・BLE (デスクトップと設定のアプリ向け) | [アプリ](fmrb_app.md#本体の設定-fmrbsystem) |
| Pub/Sub (`subscribe` / `publish`) | アプリ間メッセージング | [アプリ間通信](pubsub.md) |

### ファイル・データ

| クラス / モジュール | 役割 | 詳細 |
|---|---|---|
| `IO` / `File` / `Dir` | ファイル・ディレクトリ操作 | [ファイル・I/O](filesystem.md) |
| `FmrbFile` | パスでファイルを丸ごと読み書き。アプリを書くどの言語でも同じ | [ファイル・I/O](filesystem.md#パスで丸ごと読み書きする-fmrbfile) |
| `Log` | ロギング | [ログ](log.md) |
| `Net::HTTP` / WebSocket / TLS | ネットワーク通信 | [ネットワーク](network.md) |
| `FmrbAsterism::Link` / `Asterism::Connection` | Asterism でほかの端末とオブジェクトやトピックを共有 | [ネットワーク](network.md#asterism-端末をまたぐオブジェクトとトピック) |
| `JSON` | JSON のパース・生成 | [ユーティリティ](utilities.md#json) |
| `MessagePack` | バイナリシリアライズ | [ユーティリティ](utilities.md#messagepack) |
| `BMP332` | RGB332 BMP 画像のパース | [ユーティリティ](utilities.md#bmp332) |
| `Fmrb::Fft` | 高速フーリエ変換 (実装は実行時に選べます) | [ユーティリティ](utilities.md#fmrbfft) |

### ハードウェア・システム

| クラス / モジュール | 役割 | 詳細 |
|---|---|---|
| `GPIO` | デジタル入出力 | [ハードウェア制御](peripherals.md#gpio) |
| `I2C` | I2C 通信 | [ハードウェア制御](peripherals.md#i2c) |
| `RMT` | RMT（赤外線・WS2812B など） | [ハードウェア制御](peripherals.md#rmt) |
| `BMI270` | 6 軸センサ (Modern) | [ハードウェア制御](peripherals.md#6-軸センサ-bmi270modern-のみ) |
| `RX8900` / `RX8130` | 電池つきの時計 (RTC) | [ハードウェア制御](peripherals.md#時計-rx8900--rx8130) |
| `FmrbConst` | システム定数（バージョン、テーマ色、PROC_ID 等） | [定数・システム情報](const.md) |
| `FmrbHw` | ピン使用状況の問い合わせ | [定数・システム情報](const.md#fmrbhw) |
| `Task` | タスク制御 | [タスク・時間](system.md#task) |
| `Machine` | システム制御（時計・遅延・リセット等） | [タスク・時間](system.md#machine) |

## メソッド横断索引

### `FmrbApp` (ライフサイクル・ウィンドウ・メッセージング)

| メソッド | 概要 |
|---|---|
| `initialize` | フレームワーク初期化（`@gfx`, `@user_area_width` / `@user_area_height` 等を準備）。アプリはファイルを読み終えたあとランタイムが作る |
| `on_create` | アプリ起動時に1回呼ばれる（初期化処理） |
| `on_update` | フレームごとに呼ばれる（戻り値=次回までの待機 ms） |
| `on_event(ev)` | キーボード／マウス／ゲームパッド／HID 受信時 |
| `on_suspend` / `on_resume` | フルスクリーンアプリへの入替時 |
| `on_destroy` | 終了時に1回呼ばれる |
| `on_checkpoint` / `on_restore` / `on_checkpoint_refused(reason)` | 運べるアプリがイメージに書かれた・イメージから続ける・断られた |
| `start` / `stop` / `destroy` | 実行制御 |
| `subscribe(topic)` / `unsubscribe(topic)` / `publish(topic, data)` | Pub/Sub |
| `send_message(dest_pid, msg_type, data)` | 直接メッセージ送信 |
| `set_window_position(x, y)` | ウィンドウ位置 |
| `clear_user_area` / `draw_window_frame` | 描画領域を消す (枠も描き直す) / 枠を描き直す |
| `window_gfx` | ウィンドウの左上を (0, 0) として描画領域の外に描く |
| `set_timer(ms) { }` / `clear_timer(id)` | 1 回限りのタイマ |
| `checkpoint` / `move_to(node_id)` | 自分をイメージに書く / 別の端末へ移す |
| `request_fullscreen(on)` / `toggle_fullscreen` | ウィンドウと全画面の切り替え |
| `wheel_rows(ev)` / `wheel_notches(ev)` | ホイールのイベントを読む |
| `theme_bg` / `theme_fg` / `theme_accent` / `theme_border` / `theme_fg_light` | システムの色 |
| `on_quit_request` | Ctrl+Q で閉じる前に呼ばれる |
| `request_early_update` | 今の待ちをすぐ終える |
| `request_file_select(mode)` | ファイル選択ダイアログ |
| `request_reload` | アプリ再読み込み |
| `ev_ctrl?(ev)` / `ev_shift?(ev)` / `ev_alt?(ev)` | 修飾キー判定 |

### `FmrbGfx` (描画)

| メソッド | 概要 |
|---|---|
| `clear(color)` / `present` | クリア／フレーム反映 |
| `set_pixel(x, y, color)` | 1ピクセル描画 |
| `draw_line(x1, y1, x2, y2, color)` | 直線 |
| `draw_rect` / `fill_rect(x, y, w, h, color)` | 矩形 |
| `draw_round_rect` / `fill_round_rect(x, y, w, h, r, color)` | 角丸矩形 |
| `draw_circle` / `fill_circle(x, y, r, color)` | 円 |
| `draw_ellipse` / `fill_ellipse(x, y, rx, ry, color)` | 楕円 |
| `draw_triangle` / `fill_triangle(x0,y0,x1,y1,x2,y2,color)` | 三角形 |
| `draw_arc` / `fill_arc(x, y, r0, r1, ang0, ang1, color)` | 円弧 |
| `draw_lines(coords, colors)` | 線をまとめて引く |
| `draw_mesh` / `draw_lines3d` | [3D の線](fmrb_gfx.md#線をまとめて引く3d-の線) |
| `blend_rect(x, y, w, h, color, mode:)` | 半透明矩形 (mode: 0=ADD, 1=XOR) |
| `set_text_size(size)` | テキストサイズ (1〜4) |
| `draw_text(x, y, text, color [, bg_color])` | 文字描画 |
| `FmrbGfx.hsv_to_rgb(h, s, v)` | 色変換 |
| `FmrbGfx.rgb_to_332(r, g, b)` | 24bit→RGB332 |
| `set_output_level(0..255)` / `set_chroma_level(0..255)` | NTSC 出力調整 (Retro のみ) |

カラー定数: `BLACK 0x00 / WHITE 0xFF / RED 0xE0 / GREEN 0x1C / BLUE 0x03 / YELLOW 0xFC / CYAN 0x1F / MAGENTA 0xE3 / GRAY 0x6D`

### `SpriteImage` / `SpriteInstance` / `GfxBlock`

| クラス | 主要メソッド |
|---|---|
| `SpriteImage` | `new(gfx, w, h, trans_color, use_trans:)` / `load_bmp(path)` / `set_target` / `reset_target` / `destroy` |
| `SpriteInstance` | `new(gfx, frame_images, x, y, z_order)` / `move(x, y)` / `visible=` / `frame=` / `destroy` |
| `GfxBlock` | `new(gfx, kwargs) { |r, kwargs| ... }` / `draw(**kwargs)` / `destroy` |

### `FmrbAudio` (`@audio`)

| メソッド | 概要 |
|---|---|
| `play(path, track: 0)` | ファイル再生 |
| `stop` / `pause` / `resume` | 再生制御 |
| `load_fmsq(slot_id, binary)` | FMSQ をスロットに読込 |
| `play_slot(slot_id)` | スロット再生 |
| `note_on(channel, freq, volume=10, duty=2, sweep=0)` | 音声合成 |
| `note_off(channel)` | 停止 |

### Pub/Sub

`subscribe(topic)` / `unsubscribe(topic)` / `publish(topic, data=nil)` / `send_message(dest_pid, msg_type, data)`

メッセージは `on_event` ではなく `_handle_system_control(msg)` から `on_control(msg)` 経由 で受信。詳細は [アプリ間通信](pubsub.md) 参照。

### `IO` / `File` / `Dir`

`File.open(path, mode, &block)`、`File.exist?` / `file?` / `directory?` / `size` / `delete`、`Dir.open(path)` / `Dir.read` / `Dir.mkdir` 等。

`FmrbFile.read(path)` / `write(path, data)` / `append` / `exist?` / `size` / `delete` / `mkdir` / `list(dir)` は、パスでファイルを丸ごと読み書きします。

### `Log`

`Log.error(msg)` / `Log.warn(msg)` / `Log.info(msg)` / `Log.debug(msg)` （または `e` / `w` / `i` / `d`、2引数版でタグ指定可）

### `GPIO` / `I2C` / `RMT`

| API | シグネチャ |
|---|---|
| `GPIO.new(pin, flags)` | `flags` = `GPIO::IN`, `GPIO::OUT`, `GPIO::PULL_UP` 等の OR |
| `I2C.new(unit:, frequency: 100_000, sda_pin:, scl_pin:, timeout: 500)` | `unit:` は `"ESP32_I2C0"` など |
| `RMT.new(pin, t0h_ns:, t0l_ns:, t1h_ns:, t1l_ns:, reset_ns:)` | NRZ 符号化タイミング |

### `FmrbConst` / `FmrbHw`

主要定数: `PLATFORM`、`PROC_ID_KERNEL` 等、`MSG_TYPE_*`、`OS_VERSION`、`MAC_ADDRESS`、`THEME_*`。
`FmrbHw.pin_status(pin)` / `pin_available?(pin)` / `pin_status_all` / `pin_count`。

### `Task` / `Machine`

`Task.pass`、`Machine.delay_ms(ms)`、`Machine.uptime_us`、`Machine.set_hwclock(epoch)`、`Machine._reboot`。

!!! warning
    `sleep` (Kernel) は `_spin` 外で tick が進まず止まることがあります。短時間の待機は `Machine.delay_ms` を使ってください（[制約事項](../limitations.md) 参照）。

## 主要インスタンス変数（`FmrbApp` 継承時）

| 変数 | 内容 |
|---|---|
| `@gfx` | `FmrbGfx` インスタンス |
| `name` | アプリ表示名（`.toml` の `app_screen_name`） |
| `platform` | `:esp32` / `:linux` |
| `running?` | アプリが動作中なら `true` |
| `fullscreen?` | フルスクリーンモードか否か |
| `@window_width` / `@window_height` | ウィンドウ全体のサイズ |
| `@user_area_width` / `@user_area_height` | アプリの描画領域のサイズ。`@gfx` とマウスのイベントはその左上を (0, 0) とする |
| `@pos_x` / `@pos_y` | ウィンドウ左上座標（スクリーン座標系）。ウィンドウを移動すると変化する |

`@fullscreen` の場合は `(@pos_x,@pos_y)` が `(0,0)` であり、スクリーンの左上を指す。

## 座標系・色フォーマット

- 座標系: アプリの描画領域の左上が原点 (0, 0) (枠のあるウィンドウでは枠の内側、それ以外はウィンドウか画面の左上)、X 右方向 / Y 下方向
- 色: RGB332（8bit, R:3 G:3 B:2）。`FmrbGfx::WHITE` などの定数か `FmrbGfx.rgb_to_332(r, g, b)` で生成

## 描画の流れ

```
描画コマンド (fill_rect 等)
  ↓ バッファに蓄積
@gfx.present
  ↓ 画面に反映
```

!!! warning "`present` を呼ばないと表示されない"
    描画系メソッドは `@gfx.present` を呼ぶまで画面に出ません。`SpriteInstance#move` 等のスプライト操作も `present` のタイミングで合成されます。

<!-- BEGIN class reference links (generated by fmruby-core tools/ti/gen_site.rb; do not edit) -->
**クラスリファレンス:** [すべてのクラス](reference/index.md)
<!-- END class reference links -->
