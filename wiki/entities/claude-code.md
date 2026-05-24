---
type: entity
tags: [claude-code, 製品, ai-coding]
created: 2026-05-16
updated: 2026-05-16
sources: 3
---

# Claude Code

AI コーディングエージェント。プロジェクトのコードベース上でタスクを計画・実行する
ツールで、IDE（Visual Studio Code など）からも利用できる [[sources/claude-code-best-practices]]。

## 特徴・構成要素

ソースから確認できる主な機能・概念:

- **CLAUDE.md** — プロジェクト固有の指示を与える設定ファイル。→ [[concepts/claude-md]]
- **Plan Mode** — 実装前に計画を立てる専用モード。超強化版の Ultraplan もある。
  → [[concepts/plan-mode]]
- **コンテキストウィンドウ** — 与えた情報をまとめる「AI のメモリ」。
  `/compact`（圧縮）・`/clear`（リセット）で管理する。→ [[concepts/context-management]]
- **Skills** — 再利用可能な AI プレイブック。→ [[concepts/skills]]
- **AI エージェント** — 条件付きで自律起動できる、より高度な自動化単位。
  → [[concepts/ai-agents]]
- **Slash コマンド** — その場で実行する命令的な操作。`allowed-tools` で権限を絞れる。
  → [[concepts/slash-commands]]

`npm install -g @anthropic-ai/claude-code` で導入するターミナル常駐プロセスで、
オフラインでも動作する [[sources/personal-llm-harness-obsidian]]。スキルは Codex CLI・
Cursor・Gemini CLI など他エージェントとも共有しうる。

## 性質

ソースは Claude Code を [[concepts/claude-as-junior-engineer|junior〜mid エンジニア]]
に例える。well-defined なタスクには非常に強いが、曖昧・肥大したコンテキストでは
失敗しやすい。速いが常に正しいわけではないため、人間のレビューが前提となる
[[sources/claude-code-best-practices]]。→ [[concepts/human-review]]

## 関連

- [[synthesis]] — Claude Code 活用に関する現時点のテーゼ
