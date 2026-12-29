# HID 機器設定 (`/etc/hid_devices.toml`)

USB 機器には、認識されないものと、認識はされるが汎用の処理では正しく読めない形式の
レポートを送るものがあります。試した機器は
[動作確認済み機器](../compatibility.md) にあります。

このファイルは後者の機器のための設定です。機器ごとに、レポートのどのビットがボタンで、どれが軸かを
書きます。カーソルが飛ぶ、違う向きに動く、ボタンは効くのに動かない、といった症状に使います。
認識されない機器は USB ドライバが対応していないので、このファイルでは直りません。

## どの配置が使われるか

システムはこの順に試します。

1. **このファイル**。ベンダ ID と製品 ID が一致する `[[mouse]]` か `[[gamepad]]` の記述が
   あれば、それを使います
2. **ブートプロトコル**。一致が無ければ、対応しているマウスには標準の 3 バイトのレポートを
   要求します
3. **自動判別**。届いたレポートがブートの形でないとき (3 バイトより長く、マウスのレポート ID で
   始まっているとき) は、12 ビットに詰めた軸を持つ Report Protocol の配置へ自動で切り替え
   ます。安価なマウスの一部がこの形式です

この 3 つのどれでも正しく動かない場合に、このファイルへの記述が必要になります。

## パソコンなしで記述を作る

**HID Inspector** を使うと、実機の上で対話的に記述を作れます。このアプリはファームウェアに
組み込まれていて `/app` には無いので、ランチャーには出ません。デスクトップで `I` を
押すと起動します。

1. **LIST** — つながっている機器から、対象の機器を選ぶ
2. **INSPECT** — 動かしたり押したりしながら、生のレポートのバイト列を見る
3. **WIZARD** — 軸を 1 つずつ動かすよう案内され、各項目の位置を割り出す
4. **RESULT** — 生成された `[[mouse]]` の記述が出るので、`S` で `/etc/hid_devices.toml` に
   追記する

以下は、記述を読んだり手で直したりするための、形式の説明です。

## `[[mouse]]`

```toml
[[mouse]]
vid = 0x046D
pid = 0xC534
name = "Logitech Unifying"
report_id = 0x02
report_len = 7
buttons = { offset = 0,  size = 8,  min = 0,     max = 1,    relative = false }
x       = { offset = 16, size = 12, min = -2048, max = 2047, relative = true }
y       = { offset = 28, size = 12, min = -2048, max = 2047, relative = true }
```

| キー | 意味 |
|---|---|
| `vid` / `pid` | USB のベンダ ID と製品 ID。16 進で書きます |
| `name` | 自由な文字列。ログに出るので記述を見分けるのに使います |
| `report_id` | レポート ID のバイト。レポート ID の無い機器では省くか `-1` にします |
| `report_len` | レポートの長さ (バイト)。**レポート ID は含みません** |
| `skip_control_transfer` | `true` にすると、この機器への USB 制御転送を省きます。制御転送で止まる一部の機器に使います |
| `buttons` | ボタンのビット位置 |
| `x` / `y` | 軸の位置 |
| `wheel` | ホイールの位置。省略可。書くとホイールが有効になります |
| `protocol` | `boot` (既定) か `report` |

各項目の表には次を書きます。

| キー | 意味 |
|---|---|
| `offset` | レポートのデータの先頭からのビット位置 (レポート ID があればその後から) |
| `size` | 項目の幅 (ビット) |
| `min` / `max` | 値の範囲。`min` が負なら符号つきとして扱われます |
| `relative` | マウスのように移動量を報告するなら `true`、タッチパッドやタブレットのように位置を報告するなら `false` |

位置はバイトではなくビットです。2 バイト目の途中から始まる 12 ビットの軸は
`offset = 20` になります。汎用の処理は、この形式の軸を正しく読めません。

### ホイール

ホイールは機器ごとに指定します。`wheel` を書かなければ、デスクリプタにホイールがあっても
使いません。書くと、回した分がフォーカスのあるウィンドウに
届きます。

```toml
wheel = { offset = 24, size = 8, min = -127, max = 127, relative = true }
```

マウスをつなぐと、ホイールの有無とその位置が、このファイルに貼り付けられる形で
ログに出ます。

```
usb_task: Mouse VID=0x.... PID=0x.... reports a wheel (offset=24 size=8);
  add wheel = { offset = 24, size = 8, ... } to /etc/hid_devices.toml to use it
```

1 段が `1` で、向こう側へ回すと正の値になります。

Boot Interface のマウスが返すのはボタン・X・Y の 3 バイトで、ホイールは含まれません。
`wheel` の位置を書いても値は届きません。`protocol = "report"` を書くと、
その機器には機器自身の形式のレポートを要求し、ホイールの値を読めるようになります。ここに
書いていないマウスの扱いは変わりません。返ってくるレポートの並びは
その機器独自のものなので、HID Inspector で確認してください。調べている間は `report_len` を
長めに書いておくとレポート全体が見えます。分かったら実際の長さに直します。

ビット位置は、デスクリプタではなく実際のレポートから調べてください。Boot Interface の機器では、
USB ホスト側がデスクリプタとして意味のない値を返すためです。

## `[[gamepad]]`

```toml
[[gamepad]]
vid = 0x0F0D
pid = 0x0009
name = "HORI PAD 3 TURBO"
report_len = 19
buttons = { offset = 0,  size = 16 }
hat     = { offset = 16, size = 4 }
left_x  = { offset = 24, size = 8, center = 128 }
left_y  = { offset = 32, size = 8, center = 128 }
right_x = { offset = 40, size = 8, center = 128 }
right_y = { offset = 48, size = 8, center = 128 }
```

| キー | 意味 |
|---|---|
| `vid` / `pid` / `name` | 上と同じ |
| `report_len` | レポートの長さ (バイト) |
| `buttons` | ビットマスクの項目。`offset` と `size`。第 n ビットがボタン n になります |
| `hat` | 十字キー (ハットスイッチ)。`offset` と `size`。省略可 |
| `left_x`, `left_y`, `right_x`, `right_y`, `l2`, `r2` | 軸。`offset`、`size`、`center` |

`center` はその軸が中立のときの値です (0〜255 を返すスティックなら `128`)。倒された向きを、この値との差で
判定します。

ボタン番号はアプリに `:gamepad_down` / `:gamepad_up` の `ev[:button]` として届き、番号の
名前は `GP_*` 定数にあります。[定数・システム情報](../api/const.md) を参照してください。

## 注意

- 記述の照合は `vid` と `pid` だけで行われます。モードによって別の製品 ID を名乗る機器は、
  モードごとに記述が要ります
- 同梱のファイルには、Logitech Unifying レシーバ、Logickeyboard TITAN のタッチパッド、
  Sipeed NanoKVM-USB、HORI PAD 3 TURBO の記述が入っています。書き方の見本としても
  使えます
- ファームウェアを書き込むと、`/etc` の他のファイルと一緒にこのファイルも置き換わります。
  自分で書いた記述は、先に控えを取ってください

## 関連

- [動作確認済み機器](../compatibility.md) — 試した機器と結果
- [システム設定](system_conf.md) — `system_conf.toml` と `wifi.toml`
- [定数・システム情報](../api/const.md) — `GP_*` と `KEY_*` の定数
- [標準アプリ](../getting_started/default_apps.md) — HID Inspector
