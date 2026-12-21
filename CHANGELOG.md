# S2J Webinar Survey Service - CHANGELOG

## unreleased

## 0.2.5 - 2026-12-21

### Added

* `.cursor/rules/japanese-locale.mdc`: Cursor エージェント向け日本語ロケールルール (中国語・簡体字語彙の混入防止。README、`docs/**`、CHANGELOG 等)
* `scripts/sync-package-lock-version.mjs` と npm `version:sync:lock` / `version:check:lock`: `package.json` の `version` を `package-lock.json` のルートバージョンに同期 (`--check` で差分のみ検証)
* `scripts/apply-heading-tags.py` と npm `docs:heading-tags`: `docs_mod/**`・`docs/**` の ATX 見出しに `{@<doc>:s…}` 形式のタグを付与 (`CHANGELOG.md` は対象外。コードブロック内、各ファイル先頭見出しも対象外)

### Changed

* **repo**: `.gitignore`: ローカル向け `*.code-workspace` を除外し、共有 `.cursor/rules/**` を追跡対象に含める
* **dev**: `@s2j/docs-linter` ^1.0.41、`package-lock.json` 更新 (公開 API、`src/` 変更なし)
* **dev**: `composer.lock` — `phpstan/phpstan` 2.4.0、`nikic/php-parser` v5.10.0 (lock のみ、`composer.json` の `^2.1` 範囲内)

## 0.2.4 - 2026-11-20

### Changed

* dev: `package.json` / `package-lock.json` — `@s2j/docs-linter` ^1.0.34
* dev: `composer.lock` — `phpstan/phpstan` v2.3.7、`phpunit/phpunit` v10.5.67 (lock のみ、`composer.json` の `^2.1` / `^10.5` 範囲内)

## 0.2.3 - 2026-11-07

### Changed

* [`.github/workflows/ci.yml`](./.github/workflows/ci.yml) — 各 job の runner を `ubuntu-24.04` に固定し、`actions/checkout`・`dorny/paths-filter`・`actions/setup-node` を Node.js v24ランタイム向けメジャーに更新 (hosted runner の非推奨アノテーション対策)
* [`.github/workflows/ci.yml`](./.github/workflows/ci.yml) — `docs-lint` の Node を **24** にし、`cache: npm` を指定
* [docs/engineering/ci.md](./docs/engineering/ci.md) — 上記 runner / Actions 方針を追記

## 0.2.2 - 2026-11-05

### Changed

* docs — Zoom / webinar-service 境界の用語を「写像」から **マッピング** に統一 ([docs/architecture.md](./docs/architecture.md)、[docs/concept.md](./docs/concept.md)、[docs/overview.md](./docs/overview.md)、[docs/principles.md](./docs/principles.md)、[docs/service_spec.md](./docs/service_spec.md)、[docs/specs.md](./docs/specs.md)、[docs/status.md](./docs/status.md)、[docs/core/document_spec.md](./docs/core/document_spec.md)、[docs/core/draft_spec.md](./docs/core/draft_spec.md))
* CHANGELOG — 過去節の同語句をマッピングにそろえ (docs lint 整合)
* dev: `package.json` / `package-lock.json` — `@s2j/docs-linter` ^1.0.32
* dev: `composer.lock` — `phpstan/phpstan` v2.3.5 (lock のみ、`composer.json` の `^2.1` 範囲内)

## 0.2.1 - 2026-10-29

### Changed

* dev: `package.json` / `package-lock.json` — `@s2j/docs-linter` ^1.0.31
* dev: `composer.lock` — `phpstan/phpstan` v2.3.4 (lock のみ、`composer.json` の `^2.1` 範囲内)

## 0.2.0 - 2026-10-24

### Changed

* `composer.json` / `composer.lock` — PHP 下限 `>=8.3`、`config.platform.php` `8.3.0` (WordPress [推奨環境](https://ja.wordpress.org/about/requirements/) と `s2j/webinar-service` に合わせる。**PHP v8.1のみの環境では `composer update` 不可**)
* [`.github/workflows/ci.yml`](./.github/workflows/ci.yml) — `php-quality` の実行 PHP を v8.3に変更
* [`phpcs.xml.dist`](./phpcs.xml.dist) — 互換チェック `testVersion` を `8.3-` に変更
* [README.md](./README.md)、[docs/overview.md](./docs/overview.md)、[docs/architecture.md](./docs/architecture.md)、[docs/interfaces/php_api_spec.md](./docs/interfaces/php_api_spec.md)、[docs/status.md](./docs/status.md)、[docs/engineering/ci.md](./docs/engineering/ci.md) — 要件、CI 表記を v8.3+ に更新
* dev: `package.json` / `package-lock.json` — `@s2j/docs-linter` ^1.0.30

## 0.1.2 - 2026-10-19

### Changed

* [docs/status.md](./docs/status.md) — § [プラグインからの require](./docs/status.md#status-plugin) **3/3** (S2J Webinar Survey 連携: Packagist require、`evaluate`、draft REST; プラグイン PHPUnit と smoke へのリンク)

## 0.1.1 - 2026-10-16

### Changed

* [docs/status.md](./docs/status.md) —「100% 完了条件チェックリスト」(Webinar Service 形式)、Packagist §5/5、`merge-gate` 方針
* README — 要件 (PHP v8.1+) と Packagist `composer require` 節
* `package.json` — `lint:php`、ローカル/CI 向け `test:unit:php:local` と `pretest:*` (実行前 `composer install`)
* dev: `package-lock.json` — `@s2j/docs-linter` 依存の更新 (`textlint-rule-prh` v6.1.1等)

## 0.1.0 - 2026-10-15

### Changed

* CI: `php-quality` / `docs-lint` を [.github/workflows/ci.yml](./.github/workflows/ci.yml) に統合 (変更検知 + 条件付き job + Required `merge-gate`)。Ruleset は `merge-gate` のみ必須に更新

### Added

* Packagist: [s2j/webinar-survey-service](https://packagist.org/packages/s2j/webinar-survey-service) を submit (2026-10-15)
* GitHub [Release v0.1.0](https://github.com/stein2nd/s2j-webinar-survey-service/releases/tag/v0.1.0)、タグ `v0.1.0`

## 0.0.1 - 2026-10-15

### Added

* Composer パッケージ定義 (`s2j/webinar-survey-service`、PHP >=8.1、dev: PHPUnit / PHPStan / PHPCS、`lint:php` スクリプト)
* 公開 API の3関数と Core (正規化・検査・助言・下書き) の初版実装
* PHPUnit: 21件、`phpunit.xml` / `phpstan.neon` / `phpcs.xml.dist`
* GitHub Actions ワークフロー `php-quality` (PHPUnit / PHPStan / PHPCS)
* 配布物検証 `composer verify-dist` と `scripts/verify-composer-dist.sh`
* ローカル一括検証 `npm run quality` (`scripts/verify/all.zsh`。Webinar Service と同型の `test` / `phpstan` / `phpcs` / `validate:composer` / `verify:dist` を `package.json` に追加)

### Changed

* ドキュメント lint の `@s2j/docs-linter` を ^1.0.29に更新
* textlint の許可パターンに `#status-*` アンカー ID を追加
* [docs/status.md](./docs/status.md) の実装状況を更新
* [docs/engineering/ci.md](./docs/engineering/ci.md) のローカル手順を `npm run quality` に合わせて更新
* `composer.json` の `version` フィールドを削除 (`composer validate --strict` 向け。Packagist はタグ管理)
* `.gitignore` に `/build/` を追加 (Composer archive 生成物)

### Fixed

* CI (PHP v8.1): `phpunit/phpunit` を ^10.5に固定し、`composer.json` の `platform.php` で lock を v8.1向けに解決

## 0.0.1 - 2026-10-11

### Changed

* docs: 横断監査を確定し [archive/mod-docs-cross-alignment](./docs/archive/mod-docs-cross-alignment/) に freeze。`docs/README.md` 追加、`docs_mod/README` は正本リンク型に整理
* docs: Webinar 連携表記を通常「同期」の `attach_survey` に統一 (「作成直後」を廃止)。`concept` / `service_spec` / governance を関連プラグイン正本に一致
* docs: 同一設問に複数不足コードを許容する旨と `deficiencies` の安定順序を [validation_spec](./docs/core/validation_spec.md) に明記。必須カバレッジを [testing](./docs/testing.md) に追記
* docs: [data_contract_spec](./docs/contracts/data_contract_spec.md) の bool coerce 参照を `document_spec` にリンク。governance に `lint:docs` 対象パスと `docs_mod`→`docs` マージ規則を追記

## 0.0.1 - 2026-10-10

### Changed

* 正規化: `internal_name` / `questions` / `prompt` / `answer_kind` は欠落キーを足さない。契約表を `document_spec` に合わせた
* 助言の多重度を表で固定。trim は判定のみ。空文字 `choices` 要素は除去。`score_*` は `is_int` のみ
* `survey` の `max_questions` 欠落は例外。公開3関数は `autoload.files`。下書き分解の厳密なテンプレートは非目標と明記
* 文書 `status` と下書き候補 (DraftKind) の用語を分離。DraftKind 表に English kind を併記。例外文の Similarity 残滓を除去。改訂履歴の `max_questions` 文言を現行に合わせた

## 0.0.1 - 2026-10-09

### Fixed

* プラグイン仕様リンクを `docs_mod/specs.md` から `docs/specs.md` に更新
* usage の評価タイミングをプラグイン正本に寄せる (「保存のたびに」前提をやめる)
* kind `survey` で `document` 欠落、または `questions` 非配列は既存0件扱いと明記 (例外にしない)

### Changed

* ガバナンス見出しを「ドキュメンテーション・ガバナンス」(中黒あり) に統一
* `docs/archive/README.md` / `draft_spec.md` の表記をドキュメント lint に合わせた

## 0.0.1 - 2026-10-08

### Changed

* `docs/` / `docs_mod/` の表記をドキュメント lint に合わせた (「下記」、「際に」、読点、`フォルダー` など)
* 仕様文の「日本語を表示」系を「適切なメッセージ文を表示」に統一 (プラグイン側 i18n 前提。不足・助言の表示文言も同様)
* パネル向け表記を「レーティング・スケール」(中黒あり) に統一

## 0.0.1 - 2026-10-07

### Added

* Composer 実装向けに、Similarity Service の `docs/` 構成に倣った仕様分割を追加 (`specs.md` 起点、overview / concept / architecture / principles、core、contracts、interfaces、engineering、governance、testing、status)
* PHPUnit 生成物は `/coverage/`、実装・改修の証跡は `docs_mod/` → `docs/archive/impl|mod-<slug>/` 三点セット、とガバナンスに記録

### Fixed

* `docs_mod` 間の齟齬: `ready` 文書は S2J Webinar が読む (マッピングは webinar-service)、初版到達点に下書きを含める、`max_questions` が1未満は `InvalidArgumentException`
* 公開関数名を `build_draft_prompt` / `parse_draft_response` に統一、`choices_unexpected` を「空でない選択肢」、下書き API の `max_questions` 未満も例外、とそろえる
* 下書き候補の形を追記 (`rating` / `long` / `short` を含む Question 形。Zoom キーは載せない)。正本は `docs/core/draft_spec.md`
* あいまいさの締め: `score_*` は evaluate 非埋め / 下書き分解のみ目安、`prompt` は focus 引き継ぎ、`too_many` 文言、規則正本は `core/`、公開面は関数3つ
* 下書き API: `build_draft_prompt` は `{ prompt_text, requested_count }`、`parse_draft_response` は context で引き継ぎ・切り詰め。正規化はデフォルト値埋めと不要キー除去。`choices` の focus 不整合は例外。契約例の分離、architecture ツリーと status の SoT 表現を修正
* 文面の締め: `requested_count` 0は `survey` のみ、`focus_index` は kind 別に必須、bool は coerce (不足コードなし)、用語は「デフォルト値」に統一
* 契約表を「入力 / 正規化後」に分離。bool coerce を明示リスト化し、PHP `(bool)` キャストは使わないと記録

### Changed

* `docs_mod/service_spec.md` の設問総数の上限を、プラグインのサイト設定が渡す値に確定 (未設定の初期値は6。ライブラリには埋め込まない)
* 誘導と二重の問いは初版では判定しない、と記録 (周知はプラグインのパネル指針)
* 未決事項から、設問総数の上限と誘導・二重問いの判定を外す
* 答え方を `closed` / `open` から `single` / `multiple` / `short` / `long` / `rating` の5つに変更 (`rating` 用の境界・ラベル欄を追加)
* Zoom へのマッピングを本ライブラリの外 (S2J Webinar Service) に確定し、初版5種の `type` 対応を記録
* 画像・スキップ・マッチング・ランク・空欄記入は初版以降の検討とし、未決事項のマッピング項目を外す
* 確定した仕様キットを `docs_mod/` から `docs/` に移行。`docs_mod/` は以降の改訂案の起草用として残す
* README にライブラリ概要と `docs/` / `docs_mod/` / archive への導線を追加
* `lint:docs` の対象に `docs_mod/**/*.md` を追加
* `.gitattributes` で `docs_mod` を Composer 配布物から除外
* `docs_mod/README.md` を追加 (改訂案とイニシアチブ証跡三点の起草手順)

## 0.0.1 - 2026-10-06

### Added

* 確定前のサービス仕様を `docs_mod/service_spec.md` に記載
* ドキュメント lint を追加 (`@s2j/docs-linter` ^1.0.27、`npm run lint:docs`、GitHub Actions)
* npm v12以降向けに `.npmrc` の `allow-git=all` と `package.json` の `allowScripts` を追加

### Changed

* `.gitignore` を Composer、Node、テスト成果物向けに拡張
* `.gitattributes` で開発専用パスを Composer 配布物から除外
* `.vscode/settings.json` で `json.schemaDownload.enable` と textlint の保存時修正を有効化
