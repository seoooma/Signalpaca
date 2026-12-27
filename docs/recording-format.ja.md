# Signalpaca の記録ファイル (.signalpaca)

[English](recording-format.md) | 日本語

監視した値を、後からサーバーとして再現できるように残す形式です。Signalpaca の「記録を開く」で、グラフと表で見ることもできます。再生する側は、このファイルだけでノードを組み立て、同じ時間の流れで値を流せます。

- UTF-8 のテキストで、1行に1つの JSON を書きます。途中で止まっても、最後の行を除いてそのまま読めます。
- 日付が変わるとファイルを分けます。どのファイルも、先頭に必要な説明と直前の値を書くので、単独で読めます。
- 同じ日に、同じ場所で記録し直すと、前のファイルに続けて書きます。そのときは先頭の行からもう一度書き、`id` も付け直します。読む側は、`type` が `recording` の行が来たら、それまでの `id` を忘れてください。
- `type` のない行は値です。読む側は、知らない `type` の行を読み飛ばしてください。

| 行 | 内容 |
|---|---|
| `{"type":"recording","version":1,"time":…}` | 先頭の1行。読めない変更をするときだけ `version` を上げます |
| 同じ行に `"kind":"snapshot"` があるとき | 連続記録ではなく、ある時点の値だけを保存したファイル。ノードが多すぎて一部を省いたときは `"truncated":true` も付きます |
| `{"type":"server","id":1,"name":…,"protocol":"opcua","url":…,"applicationUri":…,"namespaces":[…],"nodeSet":"<UANodeSet …>"}` | 接続先と、対象ノードの構造。監視を増やすと、同じ `id` の行が増えます。`nodeSet` は合わせて使います |
| `{"type":"node","id":7,"server":1,"nodeId":"ns=2;i=5","name":…,"path":["Root","Objects",…]}` | 値の行が指すノード |
| `{"n":7,"t":1798106640921,"d":{…}}` | ノード 7 の値。`t` は受信した時刻 (UNIX ミリ秒) |
| `{"type":"state","server":1,"t":…,"state":"reconnecting"}` | 接続の変化。`connected` に戻るまでの値は欠けています |

## 値 (`d`)

OPC UA の仕様 (Part 6) が定める DataValue の JSON 表現 (Compact) です。`UaType` が組み込み型の番号、`Status` が品質 (Good なら省略)、`SourceTimestamp` と `ServerTimestamp` がサーバーの付けた時刻です。64ビット整数は桁落ちを防ぐため文字列になります。元の値に戻せることは `backend/Signalpaca.Tests` で確かめています。

MQTT (`protocol` が `mqtt`) では、`d` は次のどれかです。`nodeId` はトピックで、JSON のメッセージの中の項目は、トピック、`#`、JSON Pointer (RFC 6901) を続けたものです。

| 値 | 内容 |
|---|---|
| `{"Text":"21.5"}` | メッセージの全体が UTF-8 の文字列のとき |
| `{"Base64":"…"}` | メッセージの全体が文字列ではないとき |
| `{"Json":21.5}` | 項目の値 |

ブローカーが保持していたメッセージには `"Retain":true` が付きます。QoS は残りません。

Sparkplug B の値の `nodeId` は、`spBv1.0#` に、グループ、エッジノード、デバイス (エッジノード自身の値なら空)、値の名前、テンプレートの中の項目を、JSON Pointer の書き方で続けたものです。`d` は次のとおりです。

| 項目 | 内容 |
|---|---|
| `Type` | 型。`Double`、`Int64`、`DataSet`、`Template` など |
| `Value` | 値。64ビット整数と日時は文字列 |
| `Base64` | `Bytes` と `File` の値 (`Type` は `ByteString`)。`Value` の代わりに付く |
| `Template`、`Members` | テンプレートの名前と、それぞれの項目 (この表と同じ形)。`Value` の代わりに付く |
| `Time` | 機器が付けた時刻 |
| `Status` | 値をそのまま信じられない理由。機器がオフラインなら `BadStale` など。Good なら省略 |

OPC UA PubSub の値の `nodeId` は、`$opcua-pubsub#` に、Publisher、DataSetWriter (番号。番号がなければ名前)、項目の名前、構造体の中の項目を、JSON Pointer の書き方で続けたものです。型が分かる値の `d` は、OPC UA の値と同じ形です。型が分からないときは、`UaType` と `Value` の代わりに `Json` に値が入ります。`Status` は、オフラインの Publisher の `BadStale` のように、Signalpaca が見分けた理由も入るため、番号ではなく名前です。

## ノードの構造 (`nodeSet`)

NodeSet2 XML の文字列です。「サンプルで試す」の記録には付きません (`url` は `sample` か `sample-mqtt`)。MQTT の記録にも付きません。記録した変数、そこに至る階層、プロパティ、標準にない型定義を含みます。

`node` と値の中の名前空間番号は、`namespaces` の並びを指します。`nodeSet` の中の番号は、XML の `NamespaceUris` に従います。両者は一致しないことがあるので、URI で対応付けてください。

## 残らないもの

- イベントとアラーム、メソッドの動き、書き込みへの反応
- 監視の更新周期より細かい変化
- 接続が切れていた間の値

ファイルには接続先のアドレスが入ります。パスワードと証明書は入りません。
