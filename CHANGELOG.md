<!-- markdownlint-configure-file {"MD024": {"siblings_only": true}} -->

# Changelog

このファイルはこのプロジェクトの主要な変更履歴を記録します。

運用方針:

- 形式は Keep a Changelog を参考
- バージョンは `v0.x.y` で管理
- 変更区分は `Added / Changed / Fixed` を基本とする

## [v0.3.0] - 2026-12-13

### Changed

- ガイド名称を「Vibe Coding Preflight Guide」から「Agentic Coding Preflight Guide」へ変更（公開URL・リポジトリ名は維持）
- 本文全体を「バイブコーディング」から「エージェンティック・コーディング」（AIエージェントが計画・実装・テストを担う開発）前提の記述へ更新
- 全体像の図に「検証・判断」工程を追加し、V字モデルの説明にAI生成テストの限界を追記
- 安全性の章をOWASP Top 10:2025の分類に対応させ、サプライチェーン（スロップスクワッティング）を追加
- ルールファイルの例を `.cursorrules` から `AGENTS.md` / ツール別ルールファイルへ更新
- Deep Diveプロンプトと用語コピー用プロンプトをエージェント前提の文面に更新
- `404.html` のタイトル、`sitemap.xml` の lastmod、README を更新

### Added

- 名称変更の経緯と、バイブコーディング／エージェンティック・コーディングの違いの説明
- 設計の章に「仕様駆動開発」と「計画と実装を分ける」進め方
- 品質の章に「検証のループ」（テストをガードレールに、差分確認、バージョン管理）
- 安全性の章に「AIエージェント自身がもたらすリスク」（OWASP Top 10 for Agentic Applications 2026 を参照）と最小権限の原則
- 全体を織る章に「ルールファイル」と「コンテキストを設計する」
- チェックリスト「G. エージェントとの協働」、用語索引「エージェンティック・コーディング」分類
- 参照元に OWASP Top 10:2025、OWASP Top 10 for Agentic Applications 2026、AGENTS.md を追加

### Fixed

- フッターのバージョン表記（v0.1.2）が CHANGELOG と不一致だった問題を修正

## [v0.2.0] - 2026-02-14

### Added

- `assets/js/main.js` を追加し、ページ内インタラクション処理を外部化
- `robots.txt`、`sitemap.xml`、`404.html` を追加

### Changed

- `index.html` のインラインJavaScriptを削除し、`assets/js/main.js` を `defer` 読み込みへ変更
- `index.html` に `canonical` と `og:url` を追加
- `README.md` を最新構成（`index.html` + `assets/js/main.js` + 補助ファイル）へ更新

## [v0.2.1] - 2026-02-14

### Added

- `assets/css/styles.css` を追加し、ページスタイルを外部ファイル化

### Changed

- `index.html` のインラインCSSを削除し、`assets/css/styles.css` 参照へ変更
- `README.md` の構成説明をCSS分離後の状態に更新

## [v0.1.0] - 2026-02-14

### Added

- 公開用メタ情報（description, OGP, Twitter card, theme-color, favicon）を追加
- フッターに公開情報（バージョン、最終更新日、更新方針）を追加

### Changed

- 用語カードのカーソル挙動をクリック操作前提に統一
- 参照元の未確定URL項目を「URL確認中」として明示

### Fixed

- チェックリスト項目をキーボード（Enter / Space）で操作可能に改善
- 用語カードとDeep Diveプロンプトをキーボード操作対応
- フォーカス可視化（focus-visible）を追加
