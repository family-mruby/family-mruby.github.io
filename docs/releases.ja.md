# リリースノート

各リリースで何が変わったかを、新しい順に記録しています。ファームウェアは
[書き込みツール](https://family-mruby.github.io/family-mruby-installer/) から入れます。
動いているバージョンはシステムメニューの About で確認できます。
[Studio](getting_started/studio.md) は常に最新のものが動きます。

書き込むとフラッシュの内容は `/home` も含めて置き換わります。残したいものは先に取り出して
おいてください ([コンソール](tools/console.md))。

## 3.8.0 — 2026-12-24

新しいゲーム Swing Adventure と Vector Wing が App Store に入りました。[トップページ](index.md) のリンクから、
ブラウザで遊べます。Modern の端末では、`# @native` の印を付けた数値計算のメソッドを、アプリの起動時に
端末が機械語にして動かします。3D の線・メッシュ・霧の描画が加わり、ゲームのこまの間隔も安定しました。
ファイルマネージャでフォルダを貼り付けられ、App Store にアプリの日本語名が出ます。

NARYA v3 の WROVER の書き直しが要ります (表示側のファームは 3.8.0)。フラッシュの割り付けは変わりません。

## 3.7.0 — 2026-12-21

Modern の端末・Linux 版・ブラウザ版で、rack・Sinatra・mqtt などの Ruby の gem を App Store や
`gem install` から入れて動かせるようになり、`config.ru` で書いた Web アプリを配信できます。
アプリのメモリは必要に応じてページ単位で伸びるようになり、App Store は上部のタブと、選んだアプリの
説明の下に操作が並ぶ形になりました。ボタンとタブの角も丸くなっています。

NARYA v3 の WROVER の書き直しは要りません (表示側のファームは 3.6.0 のまま)。フラッシュの割り付けも
変わりません。

## 3.6.0 — 2026-12-19

アプリが少ないメモリで起動するようになりました。一部のアプリしか使わない gem (Asterism・MIDI・
ネットワーク・JSON など) を、アプリが名前を初めて使ったときに用意するので、小さなアプリの使うメモリはほぼ半分に
なります。P4 の基板とブラウザで地図のスクロールがなめらかになり、スプライトは重なり順を変えたり
絵の一部だけを出したりでき、Modern には canvas が 4 枚増えました。エディタは長い文書でも引数の案内を
出します。スクロールバーとランチャーの Window は角が丸くなりました。RPG デモ 2.0・星灯りの井戸・
RPG エンジンは App Store の開発のタブにあります。

NARYA v3 の WROVER は書き直しが要ります (描画のファーム 3.6.0)。フラッシュの割り付けは変わりません。

## 3.5.3 — 2026-12-12

ランチャーのタブはアプリの分類 (開発・ツール・ゲーム・メディア・デバイス・言語・デモ) で決まるように
なり、App Store から入れたアプリも同じ種類のアプリと並びます。ランチャーは画面の大きさに合わせて
広がり、App Store からアプリを入れると一覧を自動で読み直します。App Store の一覧はなめらかにスクロールし、
Window の大きさを変えても描き直されます。起動のロゴが白く光らなくなりました。

フラッシュの割り付けは 3.5.2 と同じで、描画のファームは 3.3.0 のままなので、NARYA v3 の WROVER の
書き直しは要りません。

## 3.5.2 — 2026-12-12

M5Stack CoreP4X が Modern の基板に加わり、Modern の基板のデスクトップは Spinel でコンパイルしたものになり、速くなりました。
ランチャーに分類のタブと **＋ストア** が付きました。基板のイメージに入れるアプリは絞り、ほか (家紋、
からだで音、歩いて進むなど多数) は App Store から入れます。App Store は複数の一覧を読めるようになりました。
BASIC にはメニューで選ぶツアーが入り、Ruby のアプリでは `File.read`・`File.write` などが使えます。

P4 の基板 (Tab5・CoreP4X・P4-Nano) はフラッシュの割り付けが変わったので、一度全体を書き直す必要が
あります (/home は消えます)。描画のファームは 3.3.0 のままなので、NARYA v3 の WROVER の書き直しは
要りません。前のファームで `checkpoint` したアプリは、3.5.2 では続けられません。

## 3.5.1 — 2026-12-10

不具合を直したリリースです。大きな mruby のアプリ (チャットなど) を開くと端末が再起動していたのを
直しました。3.5.0 から Ruby のコンパイラが入れ子 1 段ごとに使うスタックが大きくなり、アプリや、
アプリが require するファイルの読み込みで、アプリのスタックが足りなくなっていました。コンパイラの
使う量を小さく戻し、ESP32 の端末ではコンパイルを PSRAM の専用のスタックの上で行うようにしました
(内蔵 RAM は増えません)。

描画のファームは 3.3.0 のままなので、3.5.0 の実機ではメインのチップだけを書き込みます
(NARYA v3 の WROVER は書き直し不要)。

## 3.5.0 — 2026-12-09

Family mruby が 2026 年 12 月時点の PicoRuby と mruby で動くようになりました。コードが速くなり、JSON.parse は約 100 倍
速くなりました。アプリでは `sort_by`・`shuffle`・`Struct`・`Data`・`Fiber`・`Enumerator` など、使える
Ruby の機能が増えました。引数なしの `rand` は、CRuby と同じく小数を返すようになりました。

AtomS3R と StickS3 はフラッシュの割り付けが変わったので、一度全体を書き直す必要があります (/home は消えます)。
描画のファームは 3.3.0 のままなので、NARYA v3 の WROVER の書き直しは要りません。

## 3.4.0 — 2026-12-07

App Store のアプリが、ファイルをディレクトリに分けて置けるようになりました。大きなアプリは
いったん別の場所に書いてから入れ替えるので、インストールに失敗しても前のバージョンが残ります。
アプリが `eval` で読んだコードは、使わなくなると解放されるようになり、アプリの一部を何度読み直しても
メモリが増えません。

描画のファームは 3.3.0 のままなので、NARYA v3 の WROVER の書き直しは要りません。

## 3.3.0 — 2026-12-07

AREA512 (M5Stack Cardputer の PicoRuby の OS) 向けに書かれたアプリが、変更なしで動くように
なりました。App Store の AREA512 ランチャーが一覧を出して起動し、AREA512 tour で使える API を
確認できます。App Store は、必要なアプリを一緒に入れ、新しいファームが必要なアプリは入れません。
FmrbUI の文字入力欄で日本語が打て、Linux 版は 320x240 と 640x360 でも動きます。

描画のファームが 3.3.0 になったので、NARYA v3 の WROVER も書き直しが要ります (書き込みツールが両方を書きます)。

## 3.2.0 — 2026-12-02

書き込み直した NARYA v3 でデスクトップが起動しないのを直しました (Spinel でコンパイルした
デスクトップにし、使うメモリが半分になりました)。Linux 版は、パネルの横の HDMI のモニタに
画面と音を出せるようになり、USB でつないだ PC からシリアルで端末のファイルを読み書きできる
ようになりました。

描画のファームは 3.1.0 のままなので、NARYA v3 の WROVER は書き直し不要です。

## 3.1.1 — 2026-11-28

不具合を直したリリースです。Tab5 で Wi-Fi の画面のボタンを押すと再起動していたのを直し、
フラッシュへの一部の書き込みで端末が止まるおそれをなくし、UART の説明を 3.1.0 からの
シリアルの MIDI 出力の動きに合わせました。

描画のファームは 3.1.0 のままなので、3.1.0 の実機ではメインのチップだけを書き込みます
(NARYA v3 の WROVER は書き直し不要)。

## 3.1.0 — 2026-11-27

対象: Modern、Retro、画面の無い小型機、Linux 版、Studio。

### 変わったこと: アプリの書き方

3.0.0 向けに書いたアプリは、少し直す必要があります。

- **ファイルの末尾に起動のコードを書きません。** ファイルが定義した `FmrbApp` の子クラスを
  ランタイムが起動します。末尾の `MyApp.new.start` (と `begin`/`rescue`) は消してください。
  子クラスが 2 つ以上あるファイルは、記述に `class = "MyApp"` と書いて起動するものを指定します。
  決まらないときや起動中の例外は、理由がエラーウィンドウに出ます。 → [Hello World](getting_started/hello_world.md)
- **`@gfx` はアプリの描画領域の左上から描きます。** 枠のあるウィンドウでは枠の内側、枠なしではウィンドウの左上、
  全画面では画面の左上です。`@user_area_x0` と `@user_area_y0` は無くなったので、
  `@user_area_x0 +` の足し算を消してください。マウスの `ev[:x]` / `ev[:y]`、スプライト、UI 部品も
  同じ原点です。ウィンドウの座標が要るときは `ev[:wx]` / `ev[:wy]` と `window_gfx` を使います。
  → [描画](api/fmrb_gfx.md#座標系)
- **本体を変えるメソッドは `FmrbSystem` へ。** 本体の設定を変える 34 個のクラスメソッド
  (`reboot`、`set_wallclock`、WiFi・BLE・電源・音量の設定など) は `FmrbSystem.<名前>` になりました。
  `FmrbApp.<名前>` には、アプリが読むものが残ります。 → [アプリ](api/fmrb_app.md#本体の設定-fmrbsystem)
- `clear_time` は `clear_timer` になりました。
- **記述を `.rb` の中に。** `.app.toml` のキーは、ファイル先頭の `#---fmrb` コメントにも書けます。
  両方あるときは `.app.toml` のキーを使います。 → [アプリ設定](file_formats/app_toml.md#rb-ファイルの中の記述)
- **Lua のアプリ**は本体が用意するアプリシェルの上で動きます。`on_create` / `on_update` / `on_event` を
  定義し、グローバルの `gfx` で描きます。 → [Lua](languages/lua.md)
- **Lua と MicroPython も Ruby の引数の順に。** Lua の `gfx:draw_text` は `(x, y, text, color)` に
  なり、大きさは関数 (`FmrbApp.user_area_width()`・`user_area_height()`・`window_width()`・
  `window_height()`) になりました。MicroPython の `_fmrb.read_file` と `_fmrb.file_size` は
  `FmrbFile` に替わり、`gfx.clear()` には色が要ります。 → [ほかの言語](languages/index.md)

### 新しいこと

- **アプリから UART**。PicoRuby と同じ書き方の `UART` クラス (`UART.new(unit:, txd_pin:, rxd_pin:,
  baudrate:)`、`gets`・`puts`・`read`・`write` ほか) で、本体が使っている番号やピンは開けません。
  手で試すシリアルターミナルのアプリも入りました。Tab5 では Grove の端子が使えます。
  → [ハードウェア制御](api/peripherals.md#uart-シリアル)
- **リモートシェル**。Asterism のコンソールの Terminal から端末に入り (`remote <ノード>`)、ファイルや
  アプリを見たり変えたりできます。端末の持ち主が「受け取り」のアプリで許可したときに使え、接続中は
  メニューバーに `RS` が出ます。
- **リリースのビルドでは遠隔操作が閉じています**。持ち主が Config の遠隔操作で許し、PC を登録するまで
  使えません。→ [リモートデスクトップ](tools/remote_desktop.md)
- **エディタで 5 つまでの文書をタブで開けます**。File > New・Close も。
- **チャット** (チャットのホストが持つ部屋) と **AI ヘルパー** (Asterism 越しに先生役のホストに聞き、
  ヒントやアプリ全体をエディタに入れる)。Asterism のネットワークに入っている Modern の端末で使えます。
- P4-Nano は 640x360 で起動します。Config の Resolution の行で 426x240 か 640x360 を選べ、起動中に Shift を
  押し続けると 426x240 で起動します。
- **漢字変換**。SD カードの辞書を使って、かな入力から変換します。
  → [デスクトップ](getting_started/desktop.md#かな入力)
- **画面から WiFi**。Network の画面から Wi-Fi のページを開き、ネットワークを選んでパスワードを
  打ちます。5 つまで覚え、届く範囲でいちばん強いものにつなぎます。 → [WiFi につなぐ](getting_started/wifi.md)
- **ウィンドウメニュー**。タイトルバーの右クリックで、送る・読み直し・閉じる。
- **枠なしのウィンドウ** (`window_frame = "none"`) と、見本のアバター。
  → [アプリ設定](file_formats/app_toml.md#枠なしのウィンドウ)
- **Asterism の通信プロトコル (wire protocol) 2** (asterism gem 0.14.0)。接続がオブジェクトになり、
  トピックは型を宣言し、特定のオーナーを持たないデータは共有スペース (shared place) に置きます。3.0.0 とは通信の互換が
  ありません。 → [ネットワーク](api/network.md#asterism-端末をまたぐオブジェクトとトピック)
- **端末の間でファイルとアプリを送る** (Asterism)。受け取るかどうか、誰から受け取るかは
  「受け取り」アプリで決めます。Shell の `move` は `amove` になり、`asend`・`anodes`・`areceive` が
  加わりました。 → [Shell のコマンド](getting_started/shell.md#端末の間でアプリとファイルを運ぶ)
- **Linux 版**: 画面全体の CRT 風の表示、電源メニューのログアウト、タッチパッドのタップと
  タッチパネル、TLS のルータへの接続、arm64 のパッケージ。 → [Linux 版](getting_started/linux.md)
- **WebAssembly のアプリ**。C・TinyGo・Rust・Zig で書いて WebAssembly にコンパイルしたアプリが、
  ESP32-P4 の基板、Linux 版、シミュレータ、Studio の WAMR の上で、Ruby のアプリと同じ関数を使って
  動きます (ESP32-S3 の基板では動きません)。SDK は
  [family-mruby-sdk](https://github.com/family-mruby/family-mruby-sdk) です。各言語の同じ tour の
  アプリが `/app/tinygo`・`/app/rust`・`/app/zig`・`/app/c` に入り、Studio のページにドロップした
  アプリもそこで動きます。 → [WebAssembly のアプリ](languages/wasm.md)
- **言語に共通の関数の定義**。アプリが呼ぶ関数は、ファームウェアの型定義から Ruby・Lua・MicroPython・
  WebAssembly のどれにも生成します。Lua には音、ログ、クリップボード、時計、ウィンドウの状態、
  ファイルが加わり、MicroPython には `FmrbGfx` の残り (円弧、`get_pixel`、マスク、`blend_rect` など)、
  `FmrbApp.uptime_ms()`、64 ビットの整数が加わりました。 → [ほかの言語](languages/index.md)
- **`FmrbFile`**。パスでファイルを丸ごと読む・書く・追記する・一覧する・消す。どの言語でも同じです。
  → [ファイル・I/O](api/filesystem.md#パスで丸ごと読み書きする-fmrbfile)
- **起動時のロゴと音の変更**。ブラウン管のテレビのような動きでロゴが出て、和音が鳴ります。デスクトップが
  出るまでの時間は、2.7 秒から約 1.2 秒になりました。
  → [デスクトップ](getting_started/desktop.md#デスクトップが出るまで)
- エラーウィンドウはクリックのほか `Return`・`Esc` でも閉じます。Monitor に WebAssembly の
  ランタイムのページ、Shell の `ps` に ENGINE の欄、ランチャーに言語ごとのアイコンが加わりました。
- **ストレージを小さく**。スプライト、タイルシート、壁紙、アイコンはパレットの PNG になり
  (`SpriteImage#load_bmp` と `TileSheet` は BMP に加えて PNG も読みます)、声は IMA-ADPCM の WAV に
  なりました (`play_wav` で鳴ります)。ESP32-P4 の基板では、日本語フォントを専用のパーティションに
  移しました。 → [画像・アイコンファイル](file_formats/image_formats.md)、
  [音声](api/audio.md#録音した音を鳴らす-play_wav)、[ハードウェア](hardware.md#ストレージ-modern)
- **`/home` を WiFi で**。ファイルのエンドポイントが鍵も含めてすべてのパスを扱うので、書き込みの前に
  `/home` を退避し、あとで戻せます。 → [リモートデスクトップ](tools/remote_desktop.md#wifi-でファイルとアプリを扱う)、
  [セキュリティ](limitations.md#セキュリティ)
- `/app/test` と「歩いて進む」は、どの基板のイメージにも公開のブラウザ版にも入れないようにしました。
  WiFi で基板に送れます。

### 直したこと

- ESP32 の端末で、`Machine.delay_ms` などが頼んだ時間の約 10 分の 1 しか待っていませんでした。
- File・JSON・MIDI・Kernel のメソッドを説明どおりの動きに直しました。`Dir.chdir` の今いる場所はアプリごとに
  なり、GPIO は本体が使っているピンを断ります。
- TLS 越しの大きい Asterism のメッセージで接続が切れなくなりました (端末へのファイルの転送が遅かった原因)。
- ESP32 の端末で、`ls` やファイルの一覧のフォルダに印が付くようになりました。
- F1 のヘルプが、入れ子のクラスのメソッドの節に飛ぶようになり、String のクラスの説明が戻りました。
- 転送のアプリ (ファイルの受け取りと送り、アプリの移動、リモートシェル) を本体に入れ、使うメモリとスタックを
  減らしました。

### 書き込むときの注意

- **NARYA v3 (Retro)**: フラッシュの区画が変わりました (ファームの区画が 6 MB から 8 MB に、storage が 5 MB
  から 7.94 MB に)。書き込みツールは全部を書くので `/home` は消えます。残したいものは先に取り出してください。
- 本体と描画側のファームウェアは同じバージョンにしてください。Retro では両方のチップに書き込みます。
- 漢字変換の辞書は [GitHub のリリース](https://github.com/family-mruby/family-mruby/releases/tag/3.1.0)
  に添付しています。SD カードの `/dict/` に `fmrb_kanji.dic` を置いてください。
  → [デスクトップ](getting_started/desktop.md#かな入力)
- 実機で確認したのは Tab5 (リリースのビルド) と P4-Nano です。NARYA v3・StickS3・AtomS3R は CI のビルドと
  シミュレータで確認しました。

## 3.0.0 — 2026-11-07

Modern、Retro、画面の無い小型機、Linux 版、Studio が対象です。

### 新しいこと

- **Linux 版**。Linux のパソコンで 1 つのプログラムとして動く Family mruby です。GitHub の
  リリースに amd64 の `.deb` (Ubuntu 26.04 以降) があり、ログイン画面で選びます。
  → [Linux 版](getting_started/linux.md)
- **画面の無い小型機**。M5Stack StickS3 と AtomS3R が、Asterism のネットワーク上で 1 つのアプリを
  動かします。Web Installer から書き込めます。
- **動いているアプリを運ぶ**。`movable = true` を宣言したアプリは、イメージに書いて、同じ端末でも
  別の端末でも続きから動かせます。 → [アプリ](api/fmrb_app.md#動いているアプリを運ぶ)
- **Asterism**。同じネットワークの端末どうしが Ruby のオブジェクトを呼び合います。ゲームのホストを使う卓の
  アプリとして、ヒデ雀 (麻雀)・オセロ・お絵かきが入りました。
  → [標準アプリ](getting_started/default_apps.md#ゲーム--appgame)
- **全画面の高解像度**。`fullscreen_hires = true` のアプリは、Modern とスタジオで全画面の間だけ
  640x360 で動きます。
- **消音と音量**。メニューバーのスピーカーを押すと本体全体が消音になり、Config に 0〜10 の
  音量があります。どちらも再起動後も保たれます。全機種と Studio で同じです。
  → [デスクトップ](getting_started/desktop.md#音)
- **デスクトップのアイコン**。Launcher、Editor、Shell、File Manager といくつかのアプリが壁紙に
  並びます。ランチャーの右クリックのメニューで置いたり外したりできます。
  → [デスクトップ](getting_started/desktop.md#デスクトップのアイコン)
- **電源ボタン**がメニューバーの右端に付きました。Reset はシステムメニューからここへ移りました。
- **BLE設定受付**。本体で開く数分間だけ、Web コンソールが WiFi・Asterism の設定とキーを
  読み書きできます。それ以外のときにリモートから読まれることはありません。読み上げサービスの
  API キーは、サービスの一覧から `/home/secrets.toml` へ移りました。
  → [システムサービス](file_formats/services.md#読み上げ)
- **エディタのフォント**。View → Font で 8・12・16 ピクセルから選べ、`/home/editor.toml` に
  残ります。
- **クリップボードを 1 つに**。全アプリで共有し、Linux 版では PC の、Studio ではページの
  クリップボードとつながります。`FmrbApp.clipboard` / `FmrbApp.set_clipboard`。
- **アプリの画面を描くためのメソッド**。`@gfx` の `fit_text`・`wrap_text`・`draw_text_lines`・
  `draw_button` と、画面をまるごと描くときの `FmrbUI::HitAreas`。
  → [描画](api/fmrb_gfx.md#幅に収める)、[UI 部品](api/ui.md#画面をまるごと描くときのクリック範囲-fmrbuihitareas)
- **アプリの設定と状態**。`app_settings` (`/home`) と `app_state` (`/tmp`)。File Manager は閉じたときの
  フォルダで開き直します。 → [アプリ](api/fmrb_app.md#設定と状態の保存)
- `FmrbAudio#main_volume=` で曲の音量を変えられます。効果音の音量は変わりません。 → [音声](api/audio.md#曲の音量)
- 大きさを変えられるウィンドウには、右下の角につかむための三角が出ます。File Manager は
  削除の前に確認します。
- ランチャーの探し直しは、タイトルバーの **再読込** ボタン (か `F5`) になりました。

### 変わったこと

- **ESP32-S3 の端末のアプリのメモリ**。プールは全部で 3 つ (通常 1 つと大きい方 2 つ) で、
  同時に動くユーザアプリは 3 つまでです。 → [制約事項](limitations.md#ヒープのサイズ)
- WiFi の設定は `/home/wifi.toml` を先に、無ければ `/etc/wifi.toml` を読みます。
- 実機の HTTPS は、すべてのルート証明書ではなく、選んだルート証明書の一覧を信頼します。

### 更新するとき

core と graphics-audio のファームウェアは同じバージョンにする必要があります。Retro では両方のチップに
書き込んでください。漢字変換 (3.0.0 の後に入りました) の辞書は 3.0.0 には含まれていません。

## 2.1.0 — 2026-09-09

対象: Modern、Retro、シミュレータ、Studio。

### 新しくできること

- **Family mruby スタジオ。** ファームウェアを WebAssembly にして公開しました。デスクトップ、
  エディタ、音源が、インストールなしでブラウザのタブで動きます。
  → [Studio](getting_started/studio.md)
- **App Store。** ランチャーの先頭に並びます。公開されている一覧を WiFi で取ってきて、
  本体に載るものを示し、`/app/usr` に入れます。実機 2 種とブラウザのどれでも動きます。
- **常駐サービス (Modern)。** ネットワークでの時計合わせ、アドレスの通知、文章の読み上げを
  行うサービスが動きます。サービスの一覧はファイルで、利用者が書き換えられます。→ [システムサービス](file_formats/services.md)
- **配色の変更。** ウィンドウ枠・デスクトップ・エディタ・シェルが、システムのテーマの色を
  使います。色は `/home/colors.toml` に名前で書いて上書きできます。シェルの `color`
  コマンドでも変えられます。→ [配色](file_formats/colors.md)
- **ファイルの関連付け。** どのアプリが何を開くかを 1 つの表で決めます。 `.md` は資料として開き、`.nsf` は音楽
  プレーヤーで開き、`.rb` は動きます。→ [ファイルの関連付け](file_formats/associations.md)
- **新しいアプリ。** PicoRabbit は Markdown で書いた資料を発表します。Robo Explorer は、
  ロボットを動かすプログラムを書いて解く迷路です。Modern には動画再生・マイクの音を見るアプリ・
  6 軸センサの表示が加わりました。→ [標準アプリ](getting_started/default_apps.md)
- **エディタの日本語。** `Ctrl` + `Space` でかな入力、漢字の表示、そして全画面のエディタ。
- **全メソッドのヘルプ。** エディタの `F1` で、577 個のメソッドの説明が出ます (2 段階で表示します)。
- **UI 部品。** ボタン、一覧、チェックボックスなどをアプリから使えます。
  → [UI 部品](api/ui.md)
- **`FmrbNet.request`。** アプリを止めずにデータを取得します。実機でもブラウザでも同じ書き方です。
  → [ネットワーク](api/network.md#アプリを止めずに取得する-fmrbnetrequest)
- **マウスのホイール。** エディタ・シェル・ログ・ファイル選択が送れます。
- **WiFi 越しのファイルとアプリが Retro でも。** `/fs` と `/app` は 2 機種とも使えます。
  画面の配信は Modern の機能です。→ [リモートデスクトップ](tools/remote_desktop.md#retro-では)
- **実機ごとのホスト名。** MAC から作った `fmruby-XXXXXX.local` です。`fmruby.local` にも
  引き続き応答します。→ [WiFi につなぐ](getting_started/wifi.md#実機のホスト名)
- **`boot_splash` と `startup_app`。** 起動時のロゴと音を省く設定と、デスクトップが出たら
  指定したアプリを開く設定です。→ [デスクトップ](getting_started/desktop.md#デスクトップが出るまで)
- **WAV の再生 (Modern)。** `play_wav` が音源の上にファイルを重ねて鳴らします。
- **`/home` は利用者のファイルの場所。** サンプル・スプライト・音・資料は `/usr/share` に移り、`/home`
  は空の状態で出荷します。→ [ファイル・I/O](api/filesystem.md#利用者のファイルを置く-home)

### 変わったこと

- `on_event` で `super(ev)` を呼ぶ必要がなくなりました。基底クラスは自分の状態を `@_` 付きの
  名前に持ち、`@running` / `@name` は `running?` / `name` で読みます。2.0 向けに書いたアプリも
  動きます (`super(ev)` は空のメソッドを呼びます)。
  → [FmrbApp](api/fmrb_app.md#アプリから読めるもの)
- テーマの見本は `light` / `dark` / `cyberpunk` になりました。`classic` は無くなり、それが
  指していた配色が `light` です。
- 落ちものパズルのサンプルは BlockGame という名前になりました。
- `flappy.rb` は、他のアプリと同じ `flappy.app.rb` になりました。
- Studio はページ側で配色を選ばなくなりました。本体の Config でテーマを選びます。
- Modern のアプリ用プールは 1024 KB、`large_memory = 1` で 2048 KB になりました。Retro は
  変わりません。→ [制約事項](limitations.md#ヒープのサイズ)
- `app_spawn_margin_kb` で、アプリを起動するときにシステム側へ残す内蔵 RAM を決められます。
  → [システム設定](file_formats/system_conf.md)

### 更新するときは

!!! warning "Retro は 2 つのチップとも書き込んでください"
    2 つのチップの間の通信仕様が 4 から 5 に変わりました。2.0.x の
    `fmruby-graphics-audio` と 2.1.0 の `fmruby-core` の組み合わせでは起動しません。
    [書き込みツール](https://family-mruby.github.io/family-mruby-installer/) から両方を
    書き込んでください。→ [ファームウェアの更新](getting_started/firmware_update.md)

Modern は 1 チップ構成なので、Tab5 のファームウェアだけを書き込みます。

## 2.0.1 — 2026-08-08

保守のためのリリースです。開発機が残したキャッシュがフラッシュの中身に混ざらなくなり、
`[[launcher_exclude]]` でアプリの分類ごとランチャーから隠せるようになり、Retro の壁紙が
シミュレータと同じように WROVER へ届くようになりました。

通信仕様は 2.0.0 と同じ 4 なので、2.0.0 の実機では片方のチップだけを書き込みます。

## 2.0.0 — 2026-08-07

2 つ目の機種が加わったリリースです。

### 新しくできること

- **Modern (ESP32-P4)。** 市販の M5Stack Tab5 をブラウザから書き込んで使います。内蔵の液晶、
  スピーカー、タッチ、WiFi が使えます。→ [Modern](getting_started/modern.md)
- **リモートデスクトップ。** Tab5 が自分の画面を WiFi で配信し、同じネットワークのブラウザからパソコンの
  キーボードとマウスで操作できます。→ [リモートデスクトップ](tools/remote_desktop.md)
- **FMRuby BASIC。** Family BASIC 互換の言語です。専用のテキスト画面、スプライト、音を
  持ちます。→ [FMRuby BASIC](languages/basic.md)
- **MicroPython。** `.py` のファイルが普通のアプリとして動きます。
- **MIDI。** Tab5 の GROVE 端子からのシリアル MIDI 出力、Ruby からの MML、標準 MIDI ファイルの
  再生。→ [MIDI](api/midi.md)
- **実機の上のデバッガ。** エディタからブレークポイントと変数を見られます。同じものを
  パソコンから BLE や TCP 経由でも使えます。→ [デバッグ](tools/debugging.md)
- **`Ctrl` + `Tab`。** 動いているアプリを切り替え、全画面のアプリはその場に退避します。
  → [デスクトップ](getting_started/desktop.md)
- **アプリごとのスタック。** `.app.toml` の `task_stack_kb` で、既定より多く要るアプリに
  割り当てられます。→ [アプリの設定](file_formats/app_toml.md)
- カーネルとデスクトップの標準エンジンが Spinel (事前コンパイル) になり、起動時の走査が
  13 秒から 7.8 秒になりました。
- ファイルの置き方が今の形になりました (`/app`、`/usr/share`、`/etc`、`/var`。`/data` は
  廃止)。
- Tab5 のタッチで、2 本指のタップが右クリックになりました。

### 更新するときは

Retro は 2 つのチップとも書き込んでください。通信仕様が 3 から 4 に変わっています。

## 1.0.0 — 2026-05-19

最初のリリースです。Retro (narya-board) で、デスクトップ、ランチャー、エディタ、シェル、
タイルマップ、角の丸いウィンドウが動きます。パソコン側のブラウザで動くスプライトエディタと
マップエディタも付いています。
