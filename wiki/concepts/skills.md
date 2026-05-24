---
type: concept
tags: [claude-code, skills, 自動化]
created: 2026-05-16
updated: 2026-05-16
sources: 3
---

# Skills — 再利用可能な AI プレイブック

Skills は [[entities/claude-code]] の再利用可能な「AI プレイブック」。特定タスクを
こなす必要が出たとき、ユーザーまたは Claude 自身がスキルを起動する
[[sources/claude-code-best-practices]]。

## 設計の 2 原則

- **1 スキル＝1 ジョブ**
- スキルは**明確な入力／出力**を持つべき

## 例（ソースより）

- `design-system-audit`
- `component-generator`
- `ux-critique`
- `accessibility-check`

ソースは、スキル作成を支援する「メタスキル」が Claude Code に追加されたこと、
スキル作成プロセスが大幅に改善されたこと（「Claude Skills 2.0」と呼ばれる）にも触れる。

## 実体はマークダウンの方法論

[[sources/jarvis-obsidian-claude-code]] によれば、Skill は**段階的な手順（methodology）を
エージェントに与える単なるマークダウンファイル**。JARVIS システムは 4 つの中核 Skill で動く:

- `process-inbox` — `00-INBOX` の全ノートを読み、研ぎ、タグ付けして正しい場所へ移す。
- `weekly-connections` — 直近 7 日の capture から非自明な接続を探し、`02-CONNECTIONS` に書く。
- `generate-brief` — 強い接続を、決まった項目（ONE THING・PROOF・3 HOOKS など）の
  コンテンツブリーフに変換する。
- `write-content` — ブリーフと関連ノートを読み、ユーザーの文体で本文を書く。

各 Skill は固定のトリガー語（例: "process my inbox"）と手順を持つ。これは「1 スキル＝
1 ジョブ」「明確な入出力」という設計原則の具体例でもある。本 Wiki の `/ingest`・
`/query`・`/lint` も同じ構造の Skill。

## 公式スキルとカスタムスキル

[[sources/personal-llm-harness-obsidian]] は 2 種類のスキルを区別する:

- **公式スキル** — [[entities/steph-ango|Steph Ango]] の `kepano/obsidian-skills`
  （`obsidian-markdown`・`obsidian-bases`・`json-canvas`・`obsidian-cli`・`defuddle`）。
  ツール「そのもの」の使い方を教える。これが無いと Claude は wikilink でなく標準
  Markdown リンクを書き、グラフビューが空になる。
- **カスタムスキル** — `adr-writing`・`debrief-writing` のように、**自分の作業パターン**を
  符号化したスキル。→ [[concepts/adr]]、[[concepts/debrief]]

## Skill と Slash コマンドの違い

Skill は**記述的**（「ここでは X をこう行う」）。対して [[concepts/slash-commands|Slash
コマンド]]は**命令的**（「いま X を実行せよ」）。両者は補い合う。

## 位置づけ

繰り返し発生するワークフローを対象とする。さらに高度・自律的な自動化単位は
[[concepts/ai-agents]]。Skill は [[concepts/second-brain]] や
[[concepts/daily-capture-loop]] を機械的に回す実行単位でもある。

## 関連

- [[synthesis]]
