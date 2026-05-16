---
type: overview
tags: [log]
created: 2026-05-16
updated: 2026-05-16
---

# 作業ログ

何をいつ行ったかの追記専用記録。新しいエントリは末尾に追加する。
各エントリの見出しは `## [YYYY-MM-DD] <操作> | <タイトル>` の形式。

`grep "^## \[" wiki/log.md | tail -5` で直近の履歴を確認できる。

---

## [2026-05-16] init | Wiki を作成

LLM Wiki パターンに従ってこのリポジトリを初期化した。
スキーマ（`CLAUDE.md`）、Wiki の足場（`wiki/`）、3 つのスキル
（`/ingest`・`/query`・`/lint`）を整備。まだソースは取り込んでいない。
