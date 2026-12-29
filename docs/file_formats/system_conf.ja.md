# システム設定 (`/etc/system_conf.toml`, `/etc/wifi.toml`)

システムの起動と動作は、`/etc` にある 2 つのファイルで設定します。どちらも TOML で、
実機のエディタで編集できます。

| ファイル | 内容 |
|---|---|
| `/etc/system_conf.toml` | 画面、入力、配色、自動起動、キー割り当て、リモートデスクトップ |
| `/etc/wifi.toml` | 接続先の名前とパスワード |

!!! warning "書き込むと置き換わります"
    ファームウェアを書き込むと、`/etc` を含めたフラッシュ全体が書き換わります。変更した
    ファイルは先に退避してください ([コンソール](../tools/console.md) を参照)。

## 編集のしかた

Config ダイアログから。システムメニューの Config で、よく使う設定を変えられます
(下記)。書き戻しは行単位なので、コメントやそれ以外の設定はそのまま残ります。
実機では Save & Reboot も出ます。起動時にしか効かない設定があるためです。

エディタから。ダイアログに無い項目は、Editor でファイルを開いて書き換え、保存して
**Reset** で再起動します。

## `/etc/system_conf.toml`

### 表示

| キー | 型 | 意味 |
|---|---|---|
| `system_name` | string | 起動時と About に出る名前 |
| `display_width` / `display_height` | int | 表示バッファの大きさ。Modern は 426 x 240 か 640 x 360 ([解像度](../getting_started/desktop.md#画面の解像度-modern))、Retro は 320 x 240 |
| `display_margin_x` / `display_margin_y` | int | 画面の端に空けておく画素数。Retro ではブラウン管が端を隠す (オーバースキャン) ので余白が要りますが、Modern はバッファ全体が見えるのでどちらも 0 です |
| `default_user_app_width` / `default_user_app_height` | int | アプリの `.app.toml` に指定が無いときのウィンドウの大きさ |
| `display_mode` | string | どの表示ドライバを使うか (下記) |

`display_mode` は `ntsc_ipc` (Retro、子チップ経由のコンポジット映像)、`tab5_dsi`
(Modern、内蔵の液晶)、`sdl2` (Linux のシミュレータ)、`spi_direct`、`atom_display`、
`headless` のいずれかです。

!!! warning "綴りの間違いはエラーになりません"
    知らない `display_mode` は、エラーを出さずに `ntsc_ipc` として扱われます。Modern の基板の
    起動ログに `ntsc_ipc` と出ている場合は、値の綴りを確認してください。

### 入力

| キー | 型 | 意味 |
|---|---|---|
| `keyboard_layout` | `"jp"` / `"us"` | 使っているキーボードの配列。合っていないと記号の位置がずれます |
| `mouse_scale_x` / `mouse_scale_y` | float | カーソルの速さ。0.5 で半分、2.0 で倍 |
| `wheel_lines` | int | マウスのホイール 1 段で送る行数。アプリごとではなく本体の設定です |

### システム

| キー | 型 | 既定 | 意味 |
|---|---|---|---|
| `language` | `"en"` / `"ja"` | `"en"` | 画面の言語。`app_screen_name_<言語>` を持つアプリはこれに従います |
| `timezone` | string | | POSIX の時間帯。`JST-9`、`UTC`、`EST5` など |
| `uart_log` | string | `"auto"` | シリアルに出すログ。`"all"` は全部、`"warn"` は警告とエラーだけ、`"auto"` はリリースのファームなら `"warn"`、それ以外は `"all"`。ログビューアの内容は変わりません **(3.8.0 から)** |
| `uart_stats` | bool | `false` | タスクとメモリの表などの統計を、定期的にシリアルへ出す **(3.8.0 から)**。`debug_mode` の代わりで、古い `debug_mode` の行は無視されます |
| `max_apps` | int | (ビルドの上限) | 同時に動かせるアプリの数。ファームウェアが持つ数を超える値は、拒否ではなく上限に丸められます |
| `ble_auto_start` | bool | `true` (Tab5 は `false`) | 起動時に BLE を立ち上げる。機種によって意味が違います (下記) |
| `wifi_power_save` | bool | `true` | WiFi の省電力。`false` にすると応答が速くなり、消費電力は増えます。Config で変えるとすぐに効きます。P4-Nano と CoreP4X の既定は `false` **(3.9.0 から)** |
| `partial_present` | bool | `true` | 画面の変わった部分だけを描く。`false` にすると毎回全体を描きます **(3.9.0 から)** |
| `wifi_auto_start` | bool | `false` | 起動時に WiFi を立ち上げる |
| `app_spawn_margin_kb` | int | `30` | アプリを起動するときにシステム側へ残す内蔵 RAM (KB)。起動するとこの値を下回る場合は、起動しません。実機のみ |
| `boot_splash` | bool | `true` | 電源投入時のロゴと起動音。`false` で両方を省き、約 1.2 秒短くなります (3.0.0 では 2.7 秒) |
| `startup_app` | string | `""` | デスクトップが出たらすぐ開くアプリをパスで指定 (`/app/game/blockgame.app.rb`)。空なら通常のデスクトップ |
| `boot_mode` | string | `"desktop"` | `"app"` にすると、デスクトップを出さずに `startup_app` だけを全画面で動かす |
| `startup_app_retries` | int | `3` | `boot_mode = "app"` のアプリが落ちたとき、起動し直す回数。使い切ると理由を画面に出して止まる |
| `audio_mute` / `audio_volume` | bool / int | `false` / `7` | 消音と音量 (0〜10)。デスクトップで変えると書き換わります |
| `audio_level_min` / `audio_level_max` | float | `-50.0` / `0.0` | 音量の範囲 (dB)。Tab5 の下限の既定は -16.7 |
| `kanji_convert` | bool | `true` | かな入力での漢字変換。辞書のファイルがあるときだけ働く |
| `kanji_dict` | string | （なし） | 辞書のパス。省略すると `/sd/dict/fmrb_kanji_4m.dic`、無ければ `/sd/dict/fmrb_kanji.dic` |
| `wallpaper` | string | `""` | デスクトップの絵。空ならテーマの壁紙、`"none"` なら単色、パスを書くとそれが優先されます。`/home/backgrounds` に置いた `.png` は Config の一覧に出ます |

!!! note "Retro ではこの 2 つを同時に使えません"
    ESP32-S3 の無線は 1 系統です。`ble_auto_start` が true の場合は、`wifi_auto_start` の値に
    関係なく WiFi は起動しません。Modern の ESP32-C6 は両方を同時に動かせます。
    [WiFi につなぐ](../getting_started/wifi.md) を参照してください。

!!! note "`ble_auto_start = false` の意味は機種によって違います"
    Retro では BLE が起動しません。あとからデスクトップのメニューで起動できます。
    Modern では BLE のアドバタイズを行わず、接続を受け付けません。無線は C6 側にあり、
    WiFi でも使うので、C6 との接続は行います。C6 との接続も行わない場合は
    `wifi_auto_start` も false にします。Tab5 と CoreP4X では、Config の BLE Auto Start を変えるとすぐに
    効きます **(3.9.0 から)**。ほかの機種では次の起動から効きます。

### `[theme]`

9 色を、それぞれ RGB332 の 1 バイトで指定します。

```toml
[theme]
desktop_bg = 0xF6
menu_bg    = 0xC5
window_bg  = 0xFF
text       = 0x00
text_light = 0xFF
highlight  = 0xEE
border     = 0x60
button     = 0x60
dir_color  = 0x03
```

Config ダイアログには `light` / `dark` / `cyberpunk` の 3 つの見本があり、選んで保存すると
この 9 項目に展開されます。それ以外の配色にしたいときは手で書きます。

アプリからは同じ値を `FmrbConst::THEME_*` で読めます。システムの配色に合わせる場合に使います。[定数・システム情報](../api/const.md) を参照してください。

### `[[shortcuts]]`

デスクトップで 1 文字打つとアプリが起動する、その割り当てです。

```toml
[[shortcuts]]
key = "l"
app = "launcher"

[[shortcuts]]
key = "e"
app = "default/editor"

[[shortcuts]]
key = "n"
app = "app/tool/nsf_player.app.rb"
```

`app` には、組み込みの名前 (`launcher` / `file_manager` / `log_viewer`)、システムアプリの
場所 (`default/shell` / `default/editor`)、またはファイルの場所を書きます。
[デスクトップ](../getting_started/desktop.md) を参照してください。

### `[[launcher_exclude]]`

ランチャーに出さない `/app` の下のフォルダです。ファイルは残るので、Shell やエディタからは動かせます。

```toml
[[launcher_exclude]]
dir = "debug"
```

### `[[sync_files]]`

起動時に core からグラフィックス側へ複製するファイルです。グラフィックス側に置く必要がある
素材に使います。

```toml
[[sync_files]]
src  = "/usr/share/sounds/nsf/test.nsf"
dest = "/flash/data/test.nsf"
```

複製先の内容が既に一致していれば複製しません。

### `[remote_desktop]`

Modern 専用。WiFi 越しに画面を配信する設定です。

```toml
[remote_desktop]
enable = true
mode = "h264"              # "h264" か "mjpeg"
fps_cap = 15
jpeg_quality = 80
h264_bitrate_kbps = 1000
h264_gop = 30
```

各項目の意味は [リモートデスクトップ](../tools/remote_desktop.md) にあります。

## `/etc/wifi.toml`

```toml
[wifi]
enable = true
ssid = "your-ssid"
password = "your-password"
hostname = "fmruby"
```

| キー | 意味 |
|---|---|
| `enable` | `false` にすると、設定は残したまま接続しません |
| `ssid` / `password` | 接続先。2.4GHz 帯のみ |
| `hostname` | mDNS の名前。書かなければ WiFi の MAC の下 3 バイトから `fmruby-XXXXXX.local` になり、2 台以上あっても区別できます。どの実機も `fmruby.local` にも応答します |

公開しているファームウェアにこのファイルは入っていません。実機で作ってください。手順は
[WiFi につなぐ](../getting_started/wifi.md) にあります。

!!! note "リポジトリにも入っていません"
    `flash/etc/wifi.toml` は `.gitignore` に入れてあるので、パスワードがコミットに入ることは
    ありません。自分でファームウェアをビルドする場合は `config/wifi_p4.toml` に置けば、
    ビルドがイメージに取り込みます。

## 関連

- [デスクトップ](../getting_started/desktop.md) — Config ダイアログと、そこで変わるもの
- [WiFi につなぐ](../getting_started/wifi.md)
- [アプリ設定ファイル (.app.toml)](app_toml.md) — アプリごとの設定。こちらとは別のファイル
- [定数・システム情報](../api/const.md) — アプリからこれらの値を読む
