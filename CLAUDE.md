# CLAUDE.md

cap-catalog — ippoan org コードシンボルカタログ (catalog.sqlite + FTS5 + CLI/UI 配信基盤)。
設計の親 issue: [#1](https://github.com/ippoan/cap-catalog/issues/1) (epic)

詳細 (アーキテクチャ・経緯・命名規則・gotcha) は cap-catalog-map skill を参照。

## 方針 (変えてはいけないこと)

- `catalog.sqlite` を **唯一のシリアライズ表現**とする。全 consumer が同一 schema + FTS5 クエリを共有する
- **MCP ツールはカタログに含めない** (= コードシンボル: Rust / JS·TS / Go に集中)
- feature 注釈は **source の doc-comment 由来**に限定 (`//! @feature: <name>`)。外部 sidecar ファイルや YAML manifests には書かない
- `schema_version` を DB に保持。古ければ **warn** (fail-close はしない — 古い CLI でも read 自体は通す)
- バイナリ依存は凍結する (CLI / UI 側の実行時依存を広げない)

## ビルド / テスト

```sh
sqlite3 /tmp/catalog.sqlite < schema/catalog.sql
sqlite3 /tmp/catalog.sqlite "SELECT version FROM schema_version;"
```

CI (builder / extract workflows / CLI) は後続 issue で追加する。

## ブランチ命名

形式: `<issue-number>-<type>-<short-description>` (`type ∈ feat|fix|refactor|infra`)
issue 番号なしで実装に入らない。PR description に `Refs #N` を必ず記載。

## Git / GitHub ルール

- **`main` に直接 push しない。** PR を作る
- PR / commit キーワード: ❌ `Closes/Fixes/Resolves #N` → ✅ `Refs #N` / `Related to #N`
- `mcp__github__enable_pr_auto_merge` を reflex で呼ばない (user 明示指示時のみ)
- PR 作成後は同じ turn で `mcp__github__subscribe_pr_activity` を呼び CI を watch する

---

_共通項を直すときは [`ippoan/claude-md`](https://github.com/ippoan/claude-md) の `CLAUDE.md.template` を更新すること。_
