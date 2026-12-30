# 1 枚の PNG

下の画像は、Family mruby の画面の PNG ファイルです。拡張子を `.html` に変えてブラウザで開くと、Family mruby が起動します。

<p align="center">
  <img src="/png/family_mruby.png" width="852" alt="Family mruby のデスクトップ">
</p>

<p align="center">
  <a class="md-button md-button--primary" href="/png/family_mruby.png" download="family_mruby.png">PNG をダウンロード (5.5 MB)</a>
</p>

## 起動の手順

1. PNG をダウンロードします。
2. ファイル名を `family_mruby.png` から `family_mruby.html` に変えます。
3. ブラウザで開きます。サーバは要りません。

キーボードとマウスで操作できます。

## 使えるものと使えないもの

- 音とネットワークは使えません。使う場合は [スタジオ](studio.md) を開いてください。
- `/home` に置いたファイルは、ブラウザの中 (IndexedDB) に保存されます。ブラウザの設定によっては保存できません。
- Windows の Chrome・Edge・Firefox と Linux の Chromium で起動を確認しています。Safari とスマートフォンでは確認していません。
- SNS などに画像として貼ると、多くの場合は圧縮し直されて、起動に要るデータが消えます。渡すときは元のファイルのまま送ってください。

## 仕組み

PNG には、画像の表示に使わないデータを入れる場所 (チャンク) があります。ここに HTML、WebAssembly にした Family mruby、アプリを入れています。画像として開くソフトはこのデータを読み飛ばし、ブラウザは HTML として読みます。

[Dope OS](https://os.allar.lol/) が、同じ考え方で Linux を起動しています。

ソースコードは [fmruby-core](https://github.com/family-mruby/fmruby-core) の `edge/png/` にあります。ライセンスは GPL-3.0 です。使っているライブラリと素材のライセンスは、起動した画面の下の Licenses から読めます。
