---
type: concept
tags: [llm-wiki, アーキテクチャ, vault, 設計]
created: 2026-05-16
updated: 2026-05-16
sources: 2
---

# 3 ゾーン構成（＋スキーマ層）

[[concepts/llm-wiki-pattern|LLM Wiki パターン]]の Vault を、書き込み権限の異なる
**3 つのゾーン＋スキーマ層**に物理分離する設計 [[sources/personal-llm-harness-obsidian]]。

別の実装（[[sources/should-you-try-karpathy-llm-wiki]]）も同じ 3 層——生ソース層／
コンパイル層／ルール層——で構成し、ルール層のファイルを `SCHEMA.md` と呼ぶ。

## ゾーン

| ゾーン | 場所 | 権限 | 所有者 |
|--------|------|------|--------|
| Zone 0 — スキーマ | `CLAUDE.md` | 毎セッション読込 | 規約そのもの |
| Zone 1 — 生ソース | `raw/` | 読取専用 | 人間がキュレート、不変 |
| Zone 2 — Wiki | `wiki/` | 読み書き | エージェントが保守 |
| Zone 3 — dev | `dev/` | 承認付き書き込み | 人間＋エージェントの協働 |

「エージェントは人間がキュレートしたものに触れず、人間はエージェントが保守するものに
めったに触れない」が原則。

## 物理分離が「機能」である理由

ゾーンをフォルダで物理的に分けると、`CLAUDE.md` が「raw/ は読取専用、wiki/ は読み書き、
dev/ は承認付き」と宣言でき、それがエージェントの**運用ポリシー**になる。曖昧な依頼
（「あの論文フォルダを整理して」）が来たら、誤ったゾーンを編集する前に質問する
[[sources/personal-llm-harness-obsidian]]。

## 本 Wiki との関係

本 Wiki は Zone 0（`CLAUDE.md`）・Zone 1（`raw/`）・Zone 2（`wiki/`）を実装するが、
**Zone 3（`dev/`）は持たない**。開発の意思決定も蓄積したい場合は
[[concepts/developer-second-brain]] の導入余地がある。

## 関連

- [[concepts/organize-by-type]] — ゾーン内をさらに型で整理する
- [[concepts/claude-md]] — Zone 0 の中身
- [[synthesis]]
