# 動作確認済み機器

実機で動作確認したUSB機器を記載しています。

記載していない機器も動作する可能性がありますが、USB ドライバの機能に制約があるので、機器によって認識しないこともあります。

!!! tip "認識はされるのに動きがおかしい機器"
    カーソルが飛ぶ、違う向きに動く、ボタンは効くのに動かない、という場合は、レポート形式の
    読み方が合っていません。正しい形式は実機の HID Inspector で割り出せます。
    [HID 機器設定](file_formats/hid_devices.md) を参照してください。

!!! note "どちらの機種で確認したか"
    以下の結果は Retro (narya-board) で取ったものです。USB ホストのドライバは両機種で
    同じものが動くので、片方で動く機器はもう片方でも動くはずですが、Tab5 での再確認は
    していません。

    **Modern** には USB を使わない手もあります。M5Stack Tab5 Keyboard は I2C で本体に
    つながり、ポインタはタッチ画面が使えます。どちらも USB-A 端子を必要としません。

## キーボード

| 確認結果 | メーカー | 型番 | 備考 |
|---|---|---|---|
| OK | エレコム | FCP096BK | エレコムUSBと合わせて確認 https://www.amazon.co.jp/dp/B078HT86WB |
| Failed | バッファロー | BSKBU108ENBK | US配列。USBハブ経由で認識せず https://www.amazon.co.jp/dp/B07JHK41RD |

## マウス

| 確認結果 | メーカー | 型番 | 備考 |
|---|---|---|---|
| OK | Amazon | – | エレコムUSBと合わせて確認 https://www.amazon.co.jp/dp/B005EJH6RW |

## キーボード&マウス

| 確認結果 | メーカー | 型番 | 備考 |
|---|---|---|---|
| OK | ロジクール | MK245nBK  | https://www.amazon.co.jp/dp/B01LW8E866 |
| OK | Omikamo | – | 有線接続で確認 https://www.amazon.co.jp/dp/B0GJSV522Q |
| OK | サンワダイレクト | 400-SKB052 | 2.4GHz のワイヤレス。Retro・Tab5・P4-Nano で確認 https://direct.sanwa.co.jp/ItemPage/400-SKB052 |

## USBハブ

| 確認結果 | メーカー | 型番 | 備考 |
|---|---|---|---|
| OK | エレコム | U3H-H042BK/E | https://www.amazon.co.jp/dp/B0DVGRKJV6 |


## ゲームパッド

| 確認結果 | メーカー | 型番 | 軸数 / ボタン数 | 備考 |
|---|---|---|---|---|
|---| _未登録_ | – | – | – |

## 接続のヒント

- USBハブ経由で複数同時接続できますが、機器ごとの相性があります（キーボード + マウス + ゲームパッド）
- ロジクールのキーボード＆マウス（MK245nBK）は無線なので、本体との配線が要りません

## 関連

- [ハードウェア](hardware.md) — 接続仕様
- [起動と接続](getting_started/setup.md) — 接続手順
