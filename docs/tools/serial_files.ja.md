# シリアルでファイルを扱う

**3.2.0 で入りました**。ファームウェアがシリアルのコンソールで小さなファイル転送のプロトコルに
答えるので、端末の USB ケーブルをつないだ PC から、動いている端末のファイルの一覧・読み出し・
書き込みができます。WiFi も BLE も要りません。主な用途は、ファームウェアを全部書き込み直す
ときに `/home` を残すことです。

開発者向けのツールです。PC 側は [fmruby-core](https://github.com/family-mruby/fmruby-core)
リポジトリの `tools/fmrb_serial_fs.rb` です。

## 使う線

端末は、起動ログが出るのと同じコンソールの線で待ち受けます。

| 端末 | 線 |
|---|---|
| NARYA v3 (Retro、ESP32-S3) | UART。基板の USB シリアル変換チップ経由 (S3 自身の USB はキーボードが使います) |
| P4-Nano | UART。基板の USB シリアル変換チップ経由 |
| Tab5、AtomS3R、StickS3 | チップ自身の USB (USB-Serial-JTAG) |

ESP32 のビルドにはすべて入っており、リリースのビルドも同じです。シミュレータ、Linux 版、
スタジオにはコンソールの線が無いので、この機能もありません。3.2.0 より前のファームウェアは
答えません (ツールは終了コード 3 で終わります)。

## 扱える範囲

**鍵やパスワードを含め、すべてのファイル** を読み書きできます。WiFi のパスワードや Asterism の
鍵も含み、リリースのビルドでも同じです。ケーブルをつないでいる人を端末の持ち主とみなすためです。
WiFi と BLE の経路は今までの決まりのままで ([接続できる相手](remote_desktop.md#接続できる相手) を参照)、
この機能で広がることはありません。

`backup` と `restore` はファイルの中身を表示せず、パスとサイズだけを出します。バックアップには
WiFi のパスワードやサービスの鍵が入るので、自分だけが読める場所に置いてください。

## 使い方

fmruby-core のチェックアウトで実行します。

```
ruby tools/fmrb_serial_fs.rb info                       # board, name, firmware version
ruby tools/fmrb_serial_fs.rb ls    /home
ruby tools/fmrb_serial_fs.rb get   /home/notes.txt
ruby tools/fmrb_serial_fs.rb put   my.app.rb /app/usr/my.app.rb
ruby tools/fmrb_serial_fs.rb pull  /home/slides ./slides       # a whole tree
ruby tools/fmrb_serial_fs.rb push  ./slides /home/slides
ruby tools/fmrb_serial_fs.rb backup                     # /home, keys and all
ruby tools/fmrb_serial_fs.rb restore <backup dir>
```

ほかに `del` (ファイルか空のフォルダ)、`mkdir`、`md5`、`df`、`reboot` があります。

- **ポート** は `-p PORT`、無ければ `$FMRB_SERIAL_PORT`、無ければ `rake check-port` が
  記録したもの、無ければ `/dev/ttyUSB0` です。ポートを開けるのは 1 つのプログラムだけなので、
  シリアルモニタは先に閉じてください。
- **ポートを開くと、NARYA v3 と Tab5 は再起動します**。ツールは端末が起動して答えるまで待ちます
  (`--wait`、既定は 60 秒)。`--settle S` を付けると、起動ログが止むまでも待ちます。
- **速度**: UART では 921600、460800、230400 bps の順に切り替えを試し、どれも通らなければ
  115200 のままにします (`--baud 115200` なら最初から 115200)。USB の端末には速度の設定が
  ありません。どの行も CRC-32 を持ち、合わなければ送り直すので、線の状態が悪いときは遅くなる
  だけで、内容は壊れません。約 350 KB の `/home` は、NARYA v3 の 921600 bps で約 6 秒、Tab5 では
  2 秒未満です。
- **`put` で送ったファイル** は `<path>.part` に書かれ、端末が読み直して確認できてから
  `<path>` を置き換えます。
- **終了コード**: 0 は成功、1 は端末が断ったか転送の失敗、3 は端末が答えない (古いファームウェア、
  ポートの取り違え、ほかのプログラムがポートを使っている) です。

ツールは 1 つのファイルで、Ruby の標準ライブラリと `stty` だけを使います。端末をつないだ
Linux の PC にコピーして、そこで実行することもできます。

### /home のバックアップと書き戻し

`backup` は端末の `/home` をフォルダにコピーします (既定は `~/asterism_keys/devices/<機種>-<MAC>/`
の下の日時付きのフォルダ。フォルダを渡せばそこに置きます)。フォルダは自分だけが読める権限で作り、
最後に `manifest.json` を書きます。途中で止まった場合は、同じフォルダでもう一度実行すれば続きから
取得します。形式は [WiFi のバックアップ](remote_desktop.md#wifi-でファイルとアプリを扱う) と同じなので、
どちらのツールでも、どちらのバックアップを書き戻せます。

`restore` は内容が違うファイルだけを書き戻し、端末の `/home` にあってバックアップに無いファイルは
一覧に出すだけで削除しません。終わると端末を再起動します。動いているプログラムが古い設定を
持ったままで、書き戻した設定を上書きしないようにするためです (`--no-reboot` で再起動しません)。

## 全部を書き込み直すときに /home を残す

ファームウェアを全部書き込むと、ストレージのパーティションが書き換わり、`/home` も消えます。
ファームウェアを自分でビルドしている場合は、fmruby-core のタスクで一連の作業をまとめて実行できます。

```
rake flash:keep_home_serial
```

シリアルで `/home` をバックアップし、イメージ全体を書き込み、端末の起動を待って `/home` を
書き戻し、端末を再起動します。再起動で WiFi の設定や鍵が再び有効になります。オプションは
次のとおりです。

| オプション | 内容 |
|---|---|
| `BACKUP=dir` | バックアップを取らずに、そのバックアップを書き戻す |
| `BACKUP_DIR=dir` | バックアップの置き場所 |
| `STORAGE_ONLY=1` | ストレージのパーティションだけを書き込む |
| `SERIAL_BAUD=115200` | 速い速度を試さない |
| `PORT=` | シリアルポート |

3.2.0 より前のファームウェアが動いている端末は答えられません。先に `rake flash:app`
(ストレージのパーティションを残します) で新しいファームウェアを書き込んでから `keep_home_serial`
を実行するか、`READ_FLASH=1 DEVICE=<機種>-<MAC>` を付けてください。後者は esptool でストレージの
パーティションを丸ごと読み出す従来の方法で、かなり時間がかかります。

## 関連

- [開発ツール](index.md) — 開発ツールの一覧と、それぞれが使える端末
- [リモートデスクトップ](remote_desktop.md#wifi-でファイルとアプリを扱う) — 同じことを WiFi で行う
- [ファームウェア更新](../getting_started/firmware_update.md)
