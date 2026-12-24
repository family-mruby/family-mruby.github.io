# 定数・システム情報 (FmrbConst / FmrbHw)

## FmrbConst

システム全体で参照される定数を提供するモジュールです。

### プラットフォーム情報

| 定数 | 値 |
|---|---|
| `FmrbConst::PLATFORM` | `"linux"` または `"esp32"` |
| `FmrbConst::BOARD` | `"tab5"` / `"naryav4"` / `"atom_display"` / `"atoms3r"` / `"sticks3"` / `"narya_v3"` / `"linux"` (シミュレータと Linux 版。区別は `FmrbConst::NATIVE`) / `"wasm"` (スタジオ)。`PLATFORM` や `CHIP_MODEL` より細かく、基板ごとの配線を選ぶのに使います |
| `FmrbConst::HW_FAMILY` | `"modern"`・`"retro"`・`"mini"` (1 つのアプリだけを動かす小型機。AtomS3R と StickS3)。3 つの中で一番粗い区別で、機能が片方の系統にしか無いときはこれを見ます |
| `FmrbConst::OS_VERSION` | OS バージョン文字列 |
| `FmrbConst::GA_VERSION` | fmruby-graphics-audio 側のバージョン |
| `FmrbConst::LINK_VERSION` | UART リンクプロトコルバージョン |
| `FmrbConst::IDF_VERSION` | ESP-IDF のバージョン |
| `FmrbConst::BUILD_DATE` | このファームウェアをコンパイルした日時 (`"Mmm dd yyyy hh:mm:ss"`) |
| `FmrbConst::LANGUAGE` | `system_conf.toml` の表示言語。`"en"` か `"ja"`。`FmrbApp.language` は両エンジンで動く形でこれを読みます |

### ハードウェア情報

| 定数 | 内容 |
|---|---|
| `FmrbConst::MAC_ADDRESS` | MAC アドレス文字列 |
| `FmrbConst::CHIP_MODEL` | 例: `"ESP32-S3"` |
| `FmrbConst::CHIP_REVISION` | リビジョン番号 |
| `FmrbConst::CHIP_CORES` | コア数 |
| `FmrbConst::FLASH_SIZE_MB` | フラッシュ容量 (MB) |
| `FmrbConst::PSRAM_SIZE_MB` | PSRAM 容量 (MB) |
| `FmrbConst::RESET_REASON` | 前回再起動した理由。文字列で `POWERON`、`EXT`、`SW`、`PANIC`、`INT_WDT`、`TASK_WDT`、`WDT`、`DEEPSLEEP`、`BROWNOUT`、`SDIO`、`USB`、`JTAG`、`EFUSE`、`PWR_GLITCH`、`CPU_LOCKUP`、`UNKNOWN` のいずれか |
| `FmrbConst::HAS_WIFI` | ネットワークにつなげる機種なら `true`。[ネットワーク](network.md) を参照 |
| `FmrbConst::WHEEL_LINES` | マウスのホイール 1 段で送る行数。`system_conf.toml` から |

### プロセス管理

| 定数 | 用途 |
|---|---|
| `FmrbConst::PROC_ID_KERNEL` | カーネルプロセス ID |
| `FmrbConst::PROC_ID_HOST` | ホストプロセス ID |
| `FmrbConst::PROC_ID_SYSTEM_APP` | システムアプリ ID |
| `FmrbConst::PROC_ID_USER_APP0` 〜 `USER_APP4` | ユーザーアプリの枠。5 つあり、いくつ埋まるかは本体のメモリ次第 |

#### プロセス状態

`FmrbApp.ps` が返す各項目の `state` です。

| 定数 | 値 | 意味 |
|---|---|---|
| `PROC_STATE_FREE` | 0 | 枠が空いている |
| `PROC_STATE_INIT` | 1 | 確保して VM を作った直後。まだ動き出していません。カーネルはこの時点で起動を知らせるので、ウィンドウはもう出ています |
| `PROC_STATE_RUNNING` | 2 | 動いている |
| `PROC_STATE_SUSPENDED` | 3 | 一時停止中。`Ctrl` + `Tab` で退避した全画面アプリがこれで、タスクバーからは戻せます |
| `PROC_STATE_STOPPING` | 4 | 停止を頼まれ、後始末の途中 |

### メッセージング

| 定数 | 用途 |
|---|---|
| `MSG_TYPE_APP_CONTROL` | アプリ制御メッセージ |
| `MSG_TYPE_APP_GFX` | グラフィックメッセージ |
| `MSG_TYPE_APP_AUDIO` | オーディオメッセージ |
| `MSG_TYPE_HID_EVENT` | HID イベント（キーボード等） |

#### アプリ制御コマンド

カーネルへ送る `MSG_TYPE_APP_CONTROL` メッセージの副種別です。

| 定数 | 値 | 意味 |
|---|---|---|
| `APP_CTRL_SPAWN` | 1 | アプリを起動する |
| `APP_CTRL_KILL` | 2 | 止める |
| `APP_CTRL_SUSPEND` | 3 | 一時停止する |
| `APP_CTRL_RESUME` | 4 | 再開する |

普通のアプリがこれを自分で送ることはあまりありません。`request_run` や
`request_fullscreen` など [`FmrbApp`](fmrb_app.md) 側のメソッドが組み立ててくれます。

### 状態表示 LED

基板の LED が何を出しているかです。設定するのはカーネルで、これはその模様の名前です。

| 定数 | 値 | 意味 |
|---|---|---|
| `LED_ERR_NONE` | 0 | 異常なし |
| `LED_ERR_FATAL` | 1 | 赤の点灯。システムが停止しました |
| `LED_ERR_VERSION_MISMATCH` | 2 | 赤が 3 回速く光って間が空く。2 つのチップの版が食い違っています (Retro) |

### テーマ色（システム共通の配色）

| 定数 | 用途 |
|---|---|
| `THEME_DESKTOP_BG` | デスクトップ背景 |
| `THEME_MENU_BG` | メニュー背景 |
| `THEME_WINDOW_BG` | ウィンドウ背景 |
| `THEME_TEXT` | 通常テキスト |
| `THEME_TEXT_LIGHT` | 薄テキスト |
| `THEME_HIGHLIGHT` | 強調 |
| `THEME_BORDER` | 枠線 |
| `THEME_BUTTON` | ボタン |
| `THEME_DIR_COLOR` | ディレクトリ名。ファイル一覧でファイルと区別するための色 |

これらはすべて RGB332 値です。アプリの UI を OS の配色に合わせたい場合に使います。

### 入力デバイス: キーボード (`KEY_*`)

USB HID Usage ID。`on_event(ev)` の `ev[:scancode]` と比較します。

| カテゴリ | 定数 |
|---|---|
| 英字 | `KEY_A` .. `KEY_Z` |
| 数字 | `KEY_1` .. `KEY_9`, `KEY_0` |
| 制御 | `KEY_ENTER`, `KEY_KP_ENTER` (テンキー、3.5.2 から), `KEY_ESC`, `KEY_BACKSPACE`, `KEY_TAB`, `KEY_SPACE` |
| 記号 | `KEY_MINUS`, `KEY_EQUAL`, `KEY_LBRACKET`, `KEY_RBRACKET`, `KEY_BACKSLASH`, `KEY_SEMICOLON`, `KEY_QUOTE`, `KEY_GRAVE`, `KEY_COMMA`, `KEY_PERIOD`, `KEY_SLASH` |
| ロック | `KEY_CAPSLOCK`, `KEY_SCROLLLOCK`, `KEY_NUMLOCK` |
| ファンクション | `KEY_F1` .. `KEY_F12` |
| 編集 | `KEY_INSERT`, `KEY_HOME`, `KEY_PGUP`, `KEY_DELETE`, `KEY_END`, `KEY_PGDN` |
| 矢印 | `KEY_LEFT`, `KEY_RIGHT`, `KEY_UP`, `KEY_DOWN` |
| その他 | `KEY_PRINTSCREEN`, `KEY_PAUSE` |
| 修飾キー（個別） | `KEY_LCTRL`, `KEY_LSHIFT`, `KEY_LALT`, `KEY_LMETA`, `KEY_RCTRL`, `KEY_RSHIFT`, `KEY_RALT`, `KEY_RMETA` |

### 入力デバイス: 修飾キーマスク (`MOD_*`)

`on_event(ev)` の `ev[:modifier]` と AND を取って判定します。

| 定数 | ビット | 意味 |
|---|---|---|
| `MOD_LSHIFT` | 0x01 | 左 Shift |
| `MOD_RSHIFT` | 0x02 | 右 Shift |
| `MOD_LCTRL` | 0x04 | 左 Ctrl |
| `MOD_RCTRL` | 0x08 | 右 Ctrl |
| `MOD_LALT` | 0x10 | 左 Alt |
| `MOD_RALT` | 0x20 | 右 Alt |
| `MOD_SHIFT` | 0x03 | 左右どちらの Shift でも |
| `MOD_CTRL` | 0x0C | 左右どちらの Ctrl でも |
| `MOD_ALT` | 0x30 | 左右どちらの Alt でも |

これはこのファームウェア独自のビットで、USB HID の修飾バイトとは違います。数値を直接
書かないでください。`0x01` はここでは左 Shift ですが、HID の標準では左 Ctrl です。

Meta (Windows / Command) キーのマスクはありません。ファームウェアが渡す修飾バイトは
6 ビットで、Meta はその中にないためです。押したことは、scancode が `KEY_LMETA` /
`KEY_RMETA` の普通のキーイベントとして届きます。

!!! tip "`ev_ctrl?(ev)` / `ev_shift?(ev)` / `ev_alt?(ev)`"
    `FmrbApp` のヘルパでも判定できます。MOD_* を直接使うのは特殊なケースだけで、通常はこちらを使ってください。

### 入力デバイス: ゲームパッド (`GP_*`)

`on_event(ev)` で `ev[:type] == :gamepad_down` / `:gamepad_up` のとき `ev[:button]` がボタン番号、`:gamepad_axis` のとき `ev[:axis]` が軸番号です。

#### ボタン

| 定数 | 値 | 意味 |
|---|---|---|
| `GP_SQUARE` | 0 | □ |
| `GP_CROSS` | 1 | × |
| `GP_CIRCLE` | 2 | ○ |
| `GP_TRIANGLE` | 3 | △ |
| `GP_L1` | 4 | 左ショルダー |
| `GP_R1` | 5 | 右ショルダー |
| `GP_L2` | 6 | 左トリガー |
| `GP_R2` | 7 | 右トリガー |
| `GP_SELECT` | 8 | Select |
| `GP_START` | 9 | Start |
| `GP_L3` | 10 | 左スティック押し込み |
| `GP_R3` | 11 | 右スティック押し込み |
| `GP_UP` | 12 | 十字キー上 |
| `GP_DOWN` | 13 | 十字キー下 |
| `GP_LEFT` | 14 | 十字キー左 |
| `GP_RIGHT` | 15 | 十字キー右 |

#### 軸

| 定数 | 値 | 意味 |
|---|---|---|
| `GP_AXIS_LX` | 0 | 左スティック X |
| `GP_AXIS_LY` | 1 | 左スティック Y |
| `GP_AXIS_RX` | 2 | 右スティック X |
| `GP_AXIS_RY` | 3 | 右スティック Y |

### サンプル: キー判定

```ruby
def on_event(ev)
  if ev[:type] == :key_down
    case ev[:scancode]
    when FmrbConst::KEY_LEFT  then @x -= 4
    when FmrbConst::KEY_RIGHT then @x += 4
    when FmrbConst::KEY_SPACE then shoot
    when FmrbConst::KEY_ESC   then stop
    end
    if (ev[:modifier] || 0) & FmrbConst::MOD_CTRL != 0 &&
       ev[:scancode] == FmrbConst::KEY_S
      save_state
    end
  elsif ev[:type] == :gamepad_down
    case ev[:button]
    when FmrbConst::GP_CROSS  then jump
    when FmrbConst::GP_START  then pause
    end
  end
end
```

### その他

| 定数 | 内容 |
|---|---|
| `MAX_PATH_LEN` | パスの最大長 |

### サンプル: バージョンと環境を表示

```ruby
class SysInfo < FmrbApp
  def on_create
    clear_user_area(FmrbGfx::WHITE)
    x = 4
    y = 4
    @gfx.draw_text(x, y,      "OS: #{FmrbConst::OS_VERSION}", FmrbGfx::BLACK)
    @gfx.draw_text(x, y + 10, "Chip: #{FmrbConst::CHIP_MODEL}", FmrbGfx::BLACK)
    @gfx.draw_text(x, y + 20, "PSRAM: #{FmrbConst::PSRAM_SIZE_MB}MB", FmrbGfx::BLACK)
    @gfx.draw_text(x, y + 30, "MAC: #{FmrbConst::MAC_ADDRESS}", FmrbGfx::BLACK)
    @gfx.present
  end
end
```

## FmrbHw

ハードウェアリソース（特に GPIO ピン）の使用状況を問い合わせるモジュールです。

| メソッド | 戻り値 |
|---|---|
| `FmrbHw.pin_status(pin)` | ピンの使用状態（`Integer`、0=未使用、その他=用途別の識別子） |
| `FmrbHw.pin_available?(pin)` | 未使用なら `true` |
| `FmrbHw.pin_status_all` | `Array<Integer>`（インデックス=ピン番号、値=状態） |
| `FmrbHw.pin_count` | ピン総数 |

`pin_status` が返すのは次のどれかで、`FmrbHw` の定数になっています。

| 定数 | 値 | 意味 |
|---|---|---|
| `FmrbHw::PIN_UNUSED` | 0 | 空き |
| `FmrbHw::PIN_SYSTEM_EXCLUSIVE` | 1 | システムが確保していて、使えることはありません (USB、PSRAM、表示の線など) |
| `FmrbHw::PIN_USER_GPIO` | 2 | アプリが GPIO として確保 |
| `FmrbHw::PIN_USER_I2C` | 3 | `I2C` が確保 |
| `FmrbHw::PIN_USER_RMT` | 4 | `RMT` が確保 |
| `FmrbHw::PIN_USER_SPI` | 5 | SPI が確保 |
| `FmrbHw::PIN_USER_PWM` | 6 | PWM が確保 |
| `FmrbHw::PIN_USER_UART` | 7 | UART が確保 |

システム自身が使う I2C のピンにも名前が付いているので、基板ごとの番号を書かずに同じ
バスへ乗れます (ESP32 のみ)。

| 定数 | |
|---|---|
| `FmrbHw::PIN_I2C1_SDA` / `PIN_I2C1_SCL` | 1 本目のバス |
| `FmrbHw::PIN_I2C2_SDA` / `PIN_I2C2_SCL` | 2 本目 |

### サンプル: 全ピンを表示

```ruby
status = FmrbHw.pin_status_all
status.each_with_index do |s, i|
  Log.info("pin #{i}: #{s == 0 ? 'free' : 'used'}")
end
```

### サンプル: 使う前にチェック

```ruby
PIN = 10
unless FmrbHw.pin_available?(PIN)
  Log.error("Pin #{PIN} is in use (status=#{FmrbHw.pin_status(PIN)})")
  return
end
gpio = GPIO.new(PIN, GPIO::OUT)
```

`tool/gpio_viewer.app.rb` に GUI でピン状態を可視化するサンプルがあります。

## 関連

- ピン仕様（電気的特性、外部接続）は [ハードウェア](../hardware.md) を参照
- GPIO の使い方は [ハードウェア制御](peripherals.md#gpio) を参照

<!-- BEGIN class reference links (generated by fmruby-core tools/ti/gen_site.rb; do not edit) -->
**クラスリファレンス:** [`FmrbConst`](reference/FmrbConst.md)、[`FmrbHw`](reference/FmrbHw.md)
<!-- END class reference links -->
