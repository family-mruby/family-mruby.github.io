# Digest

ハッシュのモジュール (SHA-256)

入るのはブラウザ版 (wasm) だけ。実機・Linux sim・ネイティブ版では `Digest` が無く、先に `Object.const_defined?(:Digest)` で調べる。

---

*このページは fmruby-core の develop@90c2bb8f の API の型定義 (`sig/`) から自動で作っています。*
