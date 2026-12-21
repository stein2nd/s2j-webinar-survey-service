<!--
目的：「助言コード (保存を拒まない)」の明文化
-->

# S2J Webinar Survey Service - 助言仕様

本ドキュメントは、保存を拒まない **助言** の規則を定義します。

## 設計意図 (ゴール) `{@advice_spec:s-h001}`

回答の負担と、企画への使い道について、運営者に気付きを返します。状態は変えません。

## 責務 `{@advice_spec:s-h002}`

* 助言コードとその条件を定義すること。
* `ready` の文書にも助言を付けられること。

## 非責務 `{@advice_spec:s-h003}`

* 不足判定 ([validation_spec.md](./validation_spec.md))
* 表示用のメッセージ文 (プラグイン。国際化関数を経由)
* 誘導・二重問いの自動判定 (初版の対象外)

## 助言コード `{@advice_spec:s-h004}`

| コード | 条件 | 多重度 |
| --- | --- | --- |
| `too_many` | 設問数が、引数の上限を超える | 文書につき1回 |
| `open_before_closed` | `short` または `long` より後ろに、`single` / `multiple` / `rating` がある | 文書につき1回 |
| `required_open` | `short` または `long` が必須である | 該当設問ごと |
| `identity_not_last` | `identifies_respondent` が真の設問が、最後ではない | 文書につき1回 |
| `purpose_missing` | その設問の `purpose` が空 (trim 後) | 該当設問ごと |

「文書につき1回」は、条件が成り立つ場合にそのコードを列に1つだけ入れる。該当設問が複数でも増やさない。「該当設問ごと」は、条件に当てはまる設問の数だけ同じコードを付ける (入力順)。

## 順番の規則 (助言の根拠) `{@advice_spec:s-h005}`

* 答えやすい選択と段階評価 (`single` / `multiple` / `rating`) を先にする。
* 自由記述 (`short` / `long`) を後ろにまとめる。
* 回答者を特定する問いは、最後に置く。
* 必須の自由記述と、特定の問いは、回答を躊躇させやすいものとして助言する。

## 上限 `{@advice_spec:s-h006}`

* 上限は引数で指定する。ライブラリに初期値も下限・上限も埋めない。
* プラグインが渡す値の目安は、サイト設定で1以上15以下、未設定時は6である。
* `evaluate` の `$max_questions`、および kind `survey` の `$context['max_questions']` が欠落、非 int、または1未満の場合は、公開面で `InvalidArgumentException` とする ([../interfaces/php_api_spec.md](../interfaces/php_api_spec.md))。助言にも不足にもしない。
* 設問数が `max_questions` を超える場合は `too_many` のみである。文書の `status` は `draft` にしない。

## `purpose_missing` / `required_open` `{@advice_spec:s-purposemissing-requiredopen}`

* `purpose` が空でも `ready` にできる。
* いずれも該当設問ごとにコードを付ける (上表の多重度)。

## 関連 `{@advice_spec:s-h008}`

* 文書: [document_spec.md](./document_spec.md)
* 契約: [../contracts/data_contract_spec.md](../contracts/data_contract_spec.md)
