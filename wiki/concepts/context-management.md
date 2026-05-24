---
type: concept
tags: [claude-code, コンテキスト, ワークフロー]
created: 2026-05-16
updated: 2026-05-16
sources: 1
---

# コンテキスト管理

[[entities/claude-code]] はタスクごとにコンテキスト（情報をまとめた「AI のメモリ」＝
コンテキストウィンドウ）を構築する。出力の質はこのコンテキストで決まる
[[sources/claude-code-best-practices]]。

## 基本式

> Claude の性能 = コンテキストの質 / コンテキストの量

悪いコンテキスト → 汎用的で鈍い出力。クリーンなコンテキスト → 鋭い出力。
**量も質に影響する**点が要点で、情報は多ければよいわけではない。

## クリーンに保つルール

- リポジトリ全体をコンテキストに投入しない（大量に消費し、出力が弱くなる）。
- `CLAUDE.md` をクリーンに保つ — 指示を本体に詰め込まず参照で渡す。
  → [[concepts/claude-md]]
- `/compact` で現セッションのデータを最適化し、`/clear` でタスク切替時に
  セッションのコンテキストをリセットする。

## 関連

- [[concepts/claude-as-junior-engineer]] — 曖昧・肥大したコンテキストが失敗の主因
- [[synthesis]]
