# システムサービス (`services.toml`)

サービスは、常駐する小さな仕事です。タイマーか、トピックへの配信をきっかけに動き、
ウィンドウは持ちません。例として、ネットワークで時計を合わせるもの、文章を読み上げる
ものがあります。

サービスは、サービスホストという 1 つのアプリの中で動きます。サービスが 12 個
あっても、使うタスクと VM は 1 つずつです。アプリとして常駐させるより、使うタスクと
メモリが少なくなります。

!!! note "Modern 専用"
    サービスホストは Retro のファームウェアには入っていません。以下の内容は Retro と
    Retro のシミュレータには当てはまりません。

## 標準のサービス

| サービス | 内容 |
|---|---|
| `clock` | 時刻を保ちます |
| `hourly_chime` | 毎正時に音を鳴らします。WAV を指定すればそれを鳴らします |
| `net` | ネットワークの状態を監視し、`net/state` を配信します。アドレスが決まるとログに出ます |
| `timesync` | ネットワークにつながったら NTP で時計を合わせます |
| `tts` | 声に出して読みます。`tts/say` に配信されたものが読み上げられます |

[Studio](../getting_started/studio.md) には最初の 2 つが入っています。時計合わせと読み上げは
ブラウザ版では使いません。

## 2 つの一覧

| ファイル | 本体の置き場所 | |
|---|---|---|
| `/etc/services.toml` | `/usr/share/services/` | ファームウェアに付いてくるもの |
| `/home/services.toml` | `/home/services/` | 利用者のもの。後から読まれ、項目ごとに優先されます |

利用者の一覧には、変える項目を書きます。たとえば標準のサービスを止める場合は、
次のように書きます。

```toml
[hourly_chime]
enable = false
```

## 項目

| 項目 | |
|---|---|
| `file` | 本体のファイル名。その一覧に対応する置き場所から探します |
| `class` | その中のクラス名 |
| `enable` | `false` にすると、項目は残したまま動かしません。既定は `true` |
| `interval_ms` | `on_tick` を呼ぶ間隔。トピックを受け取ったときに動くサービスでは省けます |
| `oneshot` | `true` なら起動時に `on_start` を 1 回呼び、一覧から外します |
| `[<名前>.config]` | `ctx.config` としてサービスに渡されます |

## 自分で書く

見本を写して一覧に載せます。

```
cp /usr/share/samples/services/services.toml.example /home/services.toml
cp /usr/share/samples/services/heartbeat.rb /home/services/heartbeat.rb
```

サービスのクラスに書けるメソッドは次の 5 つです。どれも省略できます。

```ruby
class HeartbeatService
  def on_start(ctx)          # システムの他の部分は ctx を通して使う
  def on_tick(now_ms)        # interval_ms ごと
  def on_wake(now_ms)        # ctx.wake_in の後
  def on_event(topic, data)
  def on_stop
end
```

`ctx` からは `publish`、`wake_in`、`audio`、`log`、`now_ms`、`config`、`stop_self` が
使えます。

どのメソッドも短く保ってください。サービスは 1 本のタスクの上で順番に動くので、ここで
使った時間はそのまま他のサービスの待ち時間になります (50ms を超えるとホストが警告を
出します)。例外を 3 回出したサービスは自動的に止まります。他のサービスは動き続けます。

## 起動時にアプリを開く

サービスの代わりにアプリを指定することもできます。

```toml
[my_game]
app = "/app/game/robo_explorer/robo_explorer.app.rb"
fullscreen = true      # アプリ自身のウィンドウの指定より優先
delay_ms = 2000        # デスクトップが落ち着くのを待つ
restart = true         # 落ちたら起動し直す (kill したものは止まったまま)
```

## 止め方

次の 2 通りがあります。

| | |
|---|---|
| `svc stop <名前>` (または `kill <名前>`) | 止めます。再起動すると、また動きます |
| `svc disable <名前>` | 止めて、設定を保存します。再起動しても止まったままです |

元に戻すコマンドは `svc start` と `svc enable` です。保存する設定はサービスホストが
`/home/services_state.toml` に書き、`/home/services.toml` は書き換えません。シェルの
`ps` はアプリと並べてサービスも出します。Monitor も同じです。

## 読み上げ

`tts` は配信された文章を音声にします。一度読んだ文章は WAV として `/tmp` に残り、
2 回目からはネットワークなしでそれを再生します。`/tmp` は PSRAM の上にあり、再起動すると
消えます。音声は 1 回で数百キロバイトあり、フラッシュは容量と書き換え回数に限りがあるので、
フラッシュには保存しません。

音声の作り方は 2 通りあります。

```toml
[tts.config]
server = "http://192.0.2.5:50021"   # パソコンで動かす VOICEVOX
speaker = 1
timeout_ms = 3000
```

パソコンなしで、クラウドで合成することもできます。API キーはサービスの一覧ではなく、
専用のファイル `/home/secrets.toml` に書きます。

```toml
# /home/secrets.toml
[openai]
api_key = "sk-..."
```

```toml
[tts.config]
cloud_model = "gpt-4o-mini-tts"
cloud_voice = "alloy"
cloud_timeout_ms = 10000
```

サービスの一覧は普通のファイルで、リモートのファイルサービスから誰でも読めます。
`secrets.toml` は WiFi のパスワードと同じ扱いで、HTTP では読み出せず、BLE では本体で
**BLE設定受付** を開いている間だけ読めます。フラッシュ上では平文で保存されます。ログには
キーを読んだ場所が出ます。キーの値は出ません。

ネットワークなしで動かすときも、`server` の行は残してください。接続に失敗するとログが
1 行出ますが、すでに読んだ文は鳴ります。行を消すとキャッシュのキーが変わり、保存済みの
音声を使えなくなります。

ネットワークなしで、電源を入れ直した後にも鳴らす文は、WAV を `/home/voice/` に置いて
再生してください。

## 関連

- [アプリ間通信](../api/pubsub.md) — サービスが使うトピック
- [標準アプリ](../getting_started/default_apps.md) — 一覧を出す Monitor
