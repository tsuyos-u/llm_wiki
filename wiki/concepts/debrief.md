---
type: concept
tags: [開発, debrief, ポストモーテム, 学習]
created: 2026-05-16
updated: 2026-05-16
sources: 1
---

# debrief — ポストモーテム

debrief はインシデントや重要イベントを記録する、`dev/` ゾーンのパターン
[[sources/personal-llm-harness-obsidian]]。目的は**学習であって犯人探しではない**
（blameless）。→ [[concepts/developer-second-brain]]

## いつ作るか

- 本番インシデント（重大度を問わず）
- 診断に 2 時間以上かかったバグ
- 誤りと判明し巻き戻した技術判断
- スプリント／プロジェクトの終了（レトロ debrief）

## 命名と frontmatter

`dev/debriefs/YYYY-MM-DD-short-slug.md`。frontmatter に `incident-date`・`severity`
（low/medium/high/critical）・`duration-minutes`・`related-projects`・`related-adrs`。

## 構造

`TL;DR`（3 文）→ `Timeline`（時系列、明示タイムゾーン）→ `Root cause`（率直な技術分析）
→ `What worked` / `What didn't work`（**人名は出さず**システム・プロセスを記述）
→ `Action items`（`[[wikilink]]` 付きの番号リスト）→ `Generalizable learning`。

## 最重要セクション: 一般化できる学び

`Generalizable learning` が最重要。この一件を超えて何が言えるか、他システムにも
当てはまるパターンは何か。「X するシステムは Y すべき」と一文で書ければ、それは将来の
スキルのルールになりうる [[sources/personal-llm-harness-obsidian]]。

## 関連

- [[concepts/adr]]
- [[concepts/human-review]] — debrief は失敗からの規律的な学習
- [[synthesis]]
