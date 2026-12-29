# Modern (M5Stack Tab5)

改造していない M5Stack Tab5 から、Family mruby のデスクトップが出るまでの手順です。
はんだ付けとビルドは不要です。書き込みはブラウザから行い、数分かかります。

<div align="center">
  <img src="/images/photo_tab5.jpg" width="560" alt="Tab5 Keyboard を取り付けた M5Stack Tab5 で Family mruby のデスクトップが動いている">
</div>

## 用意するもの

### 必須

- [M5Stack Tab5](https://docs.m5stack.com/ja/core/Tab5) 本体
- データ通信ができる USB Type-C ケーブル (充電専用ケーブルはブラウザから見えません)
- Chrome / Edge / Opera が動くパソコン。書き込みには Web Serial を使うので、
  Firefox と Safari では書き込めません

画面、スピーカー、電池は本体に入っています。

### 文字を打つために

キーボードが要ります。方法は 2 つあります。

- **USB キーボード**を Tab5 の USB-A 端子に挿す。マウスも使いたければ USB ハブを足します。
  キーボードとハブには、認識されないものがあります。[動作確認済み機器](../compatibility.md)
  を参照してください
- **M5Stack Tab5 Keyboard** を本体に取り付ける。USB 端子を使いません

マウスは必須ではありません。画面のタッチをトラックパッドとして使えます
([タッチで操作する](#タッチで操作する) 参照)。ウィンドウを動かすような操作には、マウスの方が向いています。

<div align="center">
  <img src="/images/photo_tab5_usb.jpg" width="560" alt="ワイヤレスのキーボードとマウス。受信機を Tab5 の USB-A 端子に挿している">
  <br><em>キーボードとマウスのワイヤレスセットも使えます。受信機 1 個を USB-A 端子に挿します。ハブは要りません</em>
</div>

### あると良いもの

- **WiFi**。設定すると [リモートデスクトップ](../tools/remote_desktop.md) が使えるようになり、パソコンの
  ブラウザに Tab5 の画面が出て、パソコンのキーボードとマウスで操作できます。アプリから
  インターネットにもつながります
- **GROVE ケーブル**。センサをつないだり、外部音源に [MIDI](../api/midi.md) を送るときに使います

## ファームウェアの書き込み

Modern はチップが 1 個なので、書き込むファームウェアも 1 つです。

1. Chrome / Edge / Opera で
   [Family mruby Web Installer](https://family-mruby.github.io/family-mruby-installer/) を開く
2. USB-C ケーブルで Tab5 とパソコンをつなぐ
3. **Family mruby Modern (Tab5)** の節までスクロールする
4. 書き込むバージョンを選ぶ (既定で最新が選ばれています)
5. **Connect & Flash Tab5 firmware** を押す
6. ブラウザが出すダイアログで Tab5 のシリアルポートを選ぶ
7. 書き込みの完了を待つ。書き込みツールはチップが ESP32-P4 であることを確認し、違う場合は
   書き込みません

Tab5 はパソコンと USB-Serial-JTAG でつながるので、ボタンを押しながら挿す必要はありません
(多くの ESP32 基板とはここが違います)。書き込み後に止まった場合は、リセット
ボタンを 1 回押してください。

!!! note "書き込むとファイル領域も消えます"
    書き込みは、ファイル領域を含めたイメージ全体を上書きします。実機に置いた自作アプリや、
    書き換えた設定ファイルは、出荷時の内容に戻ります。残したいものは先にパソコンへ
    退避してください ([コンソール](../tools/console.md) を参照)。

Retro の手順と、うまくいかないときの対処は [ファームウェア更新](firmware_update.md) に
まとめてあります。

## 最初の起動

電源ボタンを押すと、この順に表示されます。

1. **テキストの起動画面**。メモリ、ファイルシステム、各ドライバと、起動の進み具合を
   順に表示します。起動に失敗したときは、止まった箇所が分かります
2. **ロゴ**。中央から開いていき、起動音が鳴ります
3. **デスクトップ**。上端にメニューバー、その下に壁紙、そしてマウスカーソル

<div align="center">
  <img src="/images/photo_tab5_boot.jpg" width="480" alt="テキストの起動画面。コアのバージョン、チップ、空きヒープと PSRAM、画面と音声">
  <br><em>起動画面。起動に失敗したときは、止まった箇所が分かります</em>
</div>

デスクトップが出て、指の動きにカーソルがついてくれば、正常に動いています。

## 画面の見方

<div align="center">
  <img src="/images/tab5_menu.png" width="600" alt="メニューバーから開いたシステムメニュー">
</div>

左上の Family mruby を押すとシステムメニューが出ます (Launcher / File Manager /
Log Viewer / Monitor / Set Clock / Config / Storage / Network / About / Reset)。バーの
右端には内蔵メモリの空き、BLE と WiFi の状態、時計が並びます。「Family mruby」の文字の右に出る四角は、
動いているアプリです。

`Ctrl` + `Q` で手前のアプリを終了、`Ctrl` + `Tab` で切り替え、デスクトップ上では 1 文字で
アプリが起動します (`L` ランチャー、`S` シェル、`E` エディタ)。

デスクトップは両機種で同じです。メニューバーの各要素の意味、ランチャーの挙動、全画面の
アプリに対する `Ctrl` + `Tab` の動きは [デスクトップ](desktop.md) にまとめてあります。

## タッチで操作する

タッチ画面は、ノートパソコンのトラックパッドのように動きます。指を滑らせた分だけ
カーソルが動き、触った場所にカーソルは移動しません。タイトルバーやスクロールバーの
ような細い部分もつかめるようにするためです。

<div align="center">
  <img src="/images/photo_tab5_touch.jpg" width="560" alt="Tab5 の画面に指を置き、ランチャーの上でカーソルを動かしているところ">
</div>

| 操作 | 結果 |
|---|---|
| 指を滑らせる | カーソルが動く。押していないので、カーソルの下のものをつかまない |
| 軽く叩く | カーソル位置で左クリック |
| 止めたまま押し続けて、動かす | 左ボタンを押した状態になり、ドラッグする。指を離すとボタンを離す |
| 2 本指で叩く | カーソル位置で右クリック |

ドラッグが始まるまでの押し続け時間は 150 ミリ秒なので、普通に叩く操作 (およそ 100 ミリ秒) は
クリックとして扱われます。

カーソルの速度は Config の `mouse_scale_x` / `mouse_scale_y` で変えられます。

## WiFi につなぐ

WiFi につなぐと [リモートデスクトップ](../tools/remote_desktop.md) と
[ネットワーク API](../api/network.md) が使えるようになります。接続先は `/etc/wifi.toml` に
書きます。このファイルは実機のエディタで作ります。

```toml
[wifi]
enable = true
ssid = "your-ssid"
password = "your-password"
hostname = "fmruby"
```

保存して Reset で再起動し、システムメニューの Network で確認します。

<div align="center">
  <img src="/images/tab5_network.png" width="600" alt="割り当てられたアドレスを表示する Network ダイアログ">
</div>

詳しい手順と、つながらないときの対処は [WiFi につなぐ](wifi.md) にあります。

!!! tip "無線を 2 つ同時に使えます"
    Modern では ESP32-C6 が WiFi と BLE を同時に受け持つので、WiFi を使いながら BLE の
    [web コンソール](../tools/console.md) も使えます。(Retro の ESP32-S3 は無線が 1 系統なので、
    どちらか一方になります。)

## パソコンから画面を見る

WiFi がつながっていれば、Tab5 は自分の画面を配信します。同じネットワークにあるパソコンの
ブラウザで

```
http://fmruby.local/
```

を開いてください。mDNS が引けない環境なら、Network ダイアログに出ているアドレスを
直接開きます。画面がそのまま出て、パソコンのキーボードとマウスで操作できます。
`Ctrl` + `Q` などのキーもそのまま効きます。

パソコンのキーボードでコードを書いて、実機で動く様子を同じ画面で確認できます。
詳しくは [リモートデスクトップ](../tools/remote_desktop.md) を参照してください。

## ファイルの置き場所

フラッシュの中のディレクトリは Unix に似た構成です。

| 場所 | 内容 |
|---|---|
| `/home` | 自分のファイル。書いた `.rb` はここに置きます |
| `/app` | 入っているアプリ。`demo` / `game` / `tool` / `basic` などに分かれています |
| `/etc` | 設定。`system_conf.toml`、`wifi.toml` |
| `/usr/share` | 同梱の素材。フォント、壁紙、音、MIDI や NSF の曲 |
| `/lib` | `require` で読める Ruby のライブラリ |
| `/var/cache` | システムが自分で作り直すキャッシュ |

## うまくいかないとき

### ブラウザにシリアルポートが出てこない

- データ通信ができる USB-C ケーブルを使ってください。充電専用は出てきません
- ハブを介さず、パソコンに直接つないでください
- Chrome / Edge / Opera を使ってください。Firefox と Safari には Web Serial がありません

### 書き込めたのに画面が出ない

- リセットボタンを 1 回押してください
- シリアルログが `boot:0x204 (DOWNLOAD)` と `waiting for download` で止まっていたら、
  書き込みモードに留まっています。リセットすれば通常起動します

### キーボードが効かない

- USB-C ではなく USB-A 端子に挿さっているか確認してください
- 認識されないキーボードやハブもあります。[動作確認済み機器](../compatibility.md) を
  参照してください
- 記号の位置がずれるときは、Config の `keyboard_layout` を `jp` か `us` に合わせて
  ください

### 時計がずれている

システムメニューの Set Clock で合わせてください。時間帯は別の設定で、Config に
あります。

## 次に読むもの

- [Hello World](hello_world.md) — 最初のアプリを書いて動かす
- [標準アプリ](default_apps.md) — 最初から入っているもの
- [リモートデスクトップ](../tools/remote_desktop.md) — パソコンのブラウザから作業する
- [API リファレンス](../api/index.md) — アプリから呼べるもの
- [ハードウェア](../hardware.md) — ピン配置と GROVE 端子
