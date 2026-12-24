# Family mruby ドキュメント

<div align="center">
  <img src="/images/topimage.png" width="500" alt="Family mruby Logo">
</div>

## Family mruby とは

Family mruby は、RubyとC言語で実装された、Rubyで書かれたアプリケーションを実行できる、マイコン向けのWindow GUI のOSです。

パソコンを利用せずとも、それ単体で、キーボードとマウス、ディスプレイをつないで、プログラミングを楽しめる環境を目指しています。

マイコン向けに作っていますが、同じシステムがブラウザのタブ ([スタジオ](getting_started/studio.md)) と、Linux のパソコンの 1 つのプログラム ([Linux 版](getting_started/linux.md)) でも動きます。ボードが無くても、**[ブラウザですぐに試せます](https://family-mruby.github.io/studio/)**。

<div align="center">
  <img src="/images/photo_editor_run.jpg" width="620" alt="flappy.app.rb を開いたエディタと、そこから起動したゲームが隣のウィンドウで動いている">
  <br><em>エディタ、そのコードを実行した結果のアプリ</em>
</div>

[PicoRuby](https://github.com/picoruby/picoruby) を FreeRTOS の上で実行しています。
FreeRTOSのタスク機能を利用して、Rubyアプリを同時に動かすことができ、それぞれが独立したメモリ領域を持ちます。

## ブラウザで遊ぶ

絵を押してページを開き、「Click to start」の画面を 1 回クリックすると、ブラウザの中で Family mruby が起動し、
公式の App Store からゲームを取得して始まります。
2 回目からは取得済みのものが動きます。どれも Ruby で書かれていて、同じものを Modern の端末にも App Store から入れられます。
キーボードのあるパソコンで開いてください。

<table>
<tr>
<td align="center" width="50%"><a href="https://family-mruby.github.io/studio/?app=swing_adventure"><img src="/images/game_swing_adventure.png" width="340" alt="Swing Adventure"></a><br><strong><a href="https://family-mruby.github.io/studio/?app=swing_adventure">Swing Adventure</a></strong><br>縄で振れて遺跡を進む横スクロールアクション<br><em>左右: 走る、Z: 跳ぶ、X: 縄</em></td>
<td align="center" width="50%"><a href="https://family-mruby.github.io/studio/?app=vector_wing"><img src="/images/game_vector_wing.png" width="340" alt="Vector Wing"></a><br><strong><a href="https://family-mruby.github.io/studio/?app=vector_wing">Vector Wing</a></strong><br>線で描いた立体シューティング<br><em>矢印: 動く、Z: 撃つ、X: ボム</em></td>
</tr>
<tr>
<td align="center" width="50%"><a href="https://family-mruby.github.io/studio/?app=dungeon_tale"><img src="/images/game_dungeon_tale.png" width="340" alt="Dungeon Tale"></a><br><strong><a href="https://family-mruby.github.io/studio/?app=dungeon_tale">Dungeon Tale</a></strong> (開発中)<br>4 人で潜る一人称の迷宮 RPG<br><em>矢印、Enter</em></td>
<td align="center" width="50%"><a href="https://family-mruby.github.io/studio/?app=nova_front"><img src="/images/game_nova_front.png" width="340" alt="Nova Front"></a><br><strong><a href="https://family-mruby.github.io/studio/?app=nova_front">Nova Front</a></strong> (開発中)<br>ターン制の戦術シミュレーション<br><em>矢印、Enter</em></td>
</tr>
</table>

## ModernとRetro

|  | **Modern** | **Retro** |
|---|---|---|
| ハードウェア | [M5Stack Tab5](https://docs.m5stack.com/ja/core/Tab5)、[M5Stack CoreP4X](hardware.md#modern-m5stack-corep4x) | [narya-board](https://github.com/family-mruby/narya-board) (専用基板) |
| 主要チップ | ESP32-P4 (デュアルコア RISC-V) + ESP32-C6 (CoreP4X は別売りの追加部品) | ESP32-S3 + ESP32-WROVER |
| 画面 | Tab5 は内蔵の 1280x720 IPS 液晶、CoreP4X は 480x480 の正方形の液晶 (どちらも MIPI-DSI) | NTSC コンポジット出力 |
| 表示バッファ | Tab5 は 426 x 240 を 3 倍に拡大、CoreP4X は 480 x 480 をそのまま | 320 x 240 |
| 音 | 内蔵スピーカー (Tab5 はヘッドホン端子も) | 3.5mm ライン出力 |
| 入力 | USB キーボード・マウス、タッチパネル (Tab5 は Tab5 Keyboard も) | USB キーボード・マウス |
| 通信 | 内蔵 ESP32-C6 経由の WiFi / BLE | ESP32-S3 の WiFi / BLE |
| その他 | WiFi経由のリモートデスクトップ | RCA 映像出力、GROVE x2、RTC |

NTSC出力を持つNarya v3基板で動いていた Family mrubyは Retro と呼ぶことにしました。
Modern は、より高解像度のデジタルディスプレイを前提として、より本格的に開発環境として使うことを想定したバリエーションとして定義しています。
今は M5Stack Tab5 と M5Stack CoreP4X で使えます。HDMI 出力の専用基板 NARYA v4 も開発中です。

[機種の選択](getting_started/choose_hardware.md) に詳細を記載しています。画面の無い小型機 (M5Stack StickS3、AtomS3R) は、端末どうしが Ruby のオブジェクトを
呼び合い、動いているアプリを受け渡すネットワーク [Asterism](api/network.md#asterism-端末をまたぐオブジェクトとトピック) で
ほかの端末に加わります。

<div align="center">
  <img src="/images/photo_two_machines.jpg" width="700" alt="左が Retro、右が Modern。同じOSが動いいます">
  <br><em>左が Retro (Narya v3基板 をモニタにつないできる)、右が Modern (M5Stack Tab5)</em>
</div>

<div align="center">
  <a href="https://family-mruby.github.io/studio/"><img src="/images/photo_studio.jpg" width="700" alt="ブラウザで動く Family mruby。エディタで BlockGame のコードを開き、隣の Window でそのゲームが動いている"></a>
  <br><em>ブラウザ版 (<a href="https://family-mruby.github.io/studio/">Family mruby Web Studio</a>)。インストール不要で、同じデスクトップとアプリが動きます</em>
</div>

## デモ動画

<iframe width="560" height="315" src="https://www.youtube.com/embed/9vkRaOoxJJI?si=3cVBhbfFsFDwEQny" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## 実行環境の入手

Modern は市販の [M5Stack Tab5](https://docs.m5stack.com/ja/core/Tab5) が使えます。
Tab5キーボードにも対応しています。

Retro は専用基板が必要です。[BOOTH](https://booth.pm/ja/items/8128031) で
販売しています。回路図、ガーバーデータ、BOM はすべて公開しているので、互換品を作ることも
できます。

## リポジトリ

- [ファームウェア](https://github.com/family-mruby/family-mruby)
- [基板データ](https://github.com/family-mruby/narya-board)
- [書き込みツール](https://github.com/family-mruby/family-mruby-installer)
- [Asterism](https://github.com/ruby-asterism/asterism) (端末をまたぐ Ruby のオブジェクト。CRuby の gem もあります)

## 開発の背景

昔、子供が最初に触れるプログラミング言語といえば、BASICという時代がありました。 制約は多いですが、パソコン以外にも、MSXやファミコンでBASICができるFamily BASICという製品もあり、そこからプログラミングの面白さを知り、プログラマーになった方もたくさん居られると思います。

そして現在は無料で大抵のプログラミング言語の開発環境はパソコンにインストールすることができる時代になりましたが、できることが多すぎて何をしたらよいのかわからなかったり、Hello Worldの先のゲームを作ったりするまでの環境構築ハードルが高かったり、するような気がしています。

そこで、マイコン一つでちょっとしたゲームなどをスクリプト言語で作れる環境を作ってみたい、と思って開発したのが、Family mruby です。
