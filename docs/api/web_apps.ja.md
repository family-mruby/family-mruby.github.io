# gem と Web アプリ

Modern の端末・Linux 版・[スタジオ](../getting_started/studio.md)では、CRuby 向けに書かれた
Ruby だけの gem (C の拡張を含まないもの) を入れて使えます。rack や Sinatra で書いた Web アプリも動きます **(3.7.0 から)**。
Retro・StickS3・AtomS3R では使えません。

## gem を入れる

App Store の gem の行から入れるか、[Shell](../getting_started/shell.md) で `gem` を使います。

| コマンド | 内容 |
|---|---|
| `gem search [語]` | 入れられる gem の一覧 |
| `gem install <名前> [--to sd\|internal]` | gem と、それが必要とする gem を入れます |
| `gem list` | 入っている gem と、その場所 |
| `gem remove <名前> [-f] [--from sd\|internal]` | 削除します。ほかの gem が使っているときは断り、`-f` で消します |

入れられるのは App Store の一覧にある gem です。rack・Sinatra・mqtt・erb・logger などがあります。
rubygems.org から直接は取りません。

場所を指定しなければ、microSD カードがあればカード (`/mnt/sd/lib/ruby/gems`)、無ければ本体
(`/home/lib/ruby/gems`) に入ります。入れた gem は、アプリから `require "rack"` のように使います。

## アプリが使う gem を書く

App Store に出すアプリは、使う gem を `.app.toml` に書きます。

```toml
app_gems = ["sinatra"]
```

アプリを入れるときに、足りない gem をストアが確認してから一緒に入れます。gem が必要とする gem は
書かなくてかまいません。アプリを消しても gem は残ります。

## スレッド

`Thread`・`Mutex`・`Queue`・`Monitor` が使えます。スレッドはアプリのタスクの上で順番に動くので、
受信用のスレッドを持つ mqtt のような gem も動きます。スタジオにはスレッドがありません。

## Web アプリ

`config.ru` と `.app.toml` を入れたフォルダが、1 つの Web アプリになります。
`/app/web/<名前>/` などに置くと、ランチャーに並びます。

```ruby
# config.ru
run lambda { |env|
  [200, { "content-type" => "text/html; charset=utf-8" }, ["<h1>Hello</h1>"]]
}
```

```toml
# hello.app.toml
app_screen_name = "Web: hello"
rack = "config.ru"
rack_port = 8080
default_window_width = 260
default_window_height = 130
single_instance = true
```

| キー | 内容 |
|---|---|
| `rack` | 配る `config.ru`。フォルダを書くと、その中のファイルをそのまま配ります |
| `rack_port` | 待ち受けるポート。省略すると 8080 |

起動すると、Window に URL と要求の記録が出ます。同じネットワークのブラウザでその URL を開きます。
スタジオでは **Open in a tab** を押すと、同じブラウザの別のタブで開きます。Window を閉じると止まります。

- 要求は 1 つずつ処理します。https はありません。
- 同じネットワークの誰でも開けます。[セキュリティ](../limitations.md#セキュリティ) も読んでください。
- `run`・`use`・`map` と静的なファイルだけなら、rack の gem を入れなくても動きます。
- スタジオでは、応答の `Set-Cookie` がブラウザに届きません。
- Sinatra は読み込みで深く呼び出すので、`.app.toml` に `task_stack_kb = 40` を書きます。

見本は `/app/web` にあります (hello、`use` と `map`、静的なファイル、TODO)。同じフォルダは、パソコンの
`rackup` でも動きます。

## 関連

- [アプリ設定ファイル](../file_formats/app_toml.md)
- [ネットワーク](network.md)
