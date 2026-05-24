---
type: concept
tags: [開発, adr, 意思決定]
created: 2026-05-16
updated: 2026-05-16
sources: 1
---

# ADR — アーキテクチャ決定記録

ADR（Architecture Decision Record）は、技術的な意思決定を 1 ファイル＝1 決定で残す記録。
[[sources/personal-llm-harness-obsidian]] の Vault では `dev/adr/` に置き、
**MADR（Markdown ADR）形式**を採用する。→ [[concepts/developer-second-brain]]

## 採番

`dev/adr/ADR-NNNN-short-slug.md`。`NNNN` は 4 桁ゼロ埋めの次の整数
（例 `ADR-0007-use-pgvector-for-rag.md`）。新規作成前に `dev/adr/` の全ファイルを読み、
次番号を決め、同テーマの ADR が既にあれば**新規でなく更新**する。

## frontmatter

`status`（proposed / accepted / rejected / superseded）、`decision-date`、`deciders`、
`supersedes` / `superseded-by` を持つ。

## 構造

`Context`（問題と動機）→ `Decision`（「We will use X.」と言い切る 1 段落、修飾語なし）
→ `Consequences`（Positive / Negative / Neutral）→ `Alternatives considered`
→ `References`。

## 不変性のルール

- **受理済み（accepted）の ADR は不変**。例外は status 変更（accepted → superseded）のみ。
- 古い ADR を削除しない。置き換えたら `status: superseded` にし `superseded-by` で新 ADR を指す。
- 2 つの ADR が矛盾していても、エージェントは独断で解決せず人間に報告する。

受理済みの不変性は [[concepts/agent-security]] の安全網（差分で監査可能）とも噛み合う。

## 関連

- [[concepts/debrief]] — もう一方の dev/ パターン
- [[synthesis]]
