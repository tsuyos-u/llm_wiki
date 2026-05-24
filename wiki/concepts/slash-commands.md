---
type: concept
tags: [claude-code, slash-command, 自動化]
created: 2026-05-16
updated: 2026-05-16
sources: 1
---

# Slash コマンド — 命令的なワークフロー

[[entities/claude-code|Claude Code]] の slash コマンドは、その場で実行する操作を定義する
マークダウンファイル [[sources/personal-llm-harness-obsidian]]。

## Skill との違い

- **[[concepts/skills|Skill]] は記述的**（descriptive）— 「ここでは X をこう行う」という方法論。
- **Slash コマンドは命令的**（imperative）— 「いま X を実行せよ」。

両者は補い合う。例: `/wiki-ingest` コマンドが「取り込みを実行せよ」と命じ、その手順の
細部は `CLAUDE.md` の取り込みワークフローや関連スキルが定める。

## frontmatter と allowed-tools

slash コマンドは `description`・`argument-hint`・**`allowed-tools`** を持つ。
`allowed-tools` は使用可能なツールの許可リストで、宣言されていないツールは——たとえ
コマンドが実行しようとしても——使えない。これがセキュリティ層になる。
→ [[concepts/agent-security]]

```
allowed-tools: Bash(curl:*), Bash(cat:*), Bash(ls:*), WebFetch
```

## 例（ソースより）

- `/wiki-ingest <URL|ファイル>` — ソースを取り込み、wiki に蒸留する。**書き込み前に
  計画を提示し承認を待つ**。
- `/wiki-query <質問>` — `grep` で候補を絞ってから読み、参照ファイルを wikilink で
  引用して回答する。

本 Wiki の `/ingest`・`/query`・`/lint` も同じ役割の操作（このリポジトリでは Skill として実装）。

## 関連

- [[concepts/skills]]
- [[synthesis]]
