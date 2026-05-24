---
type: source
tags: [claude-code, obsidian, セカンドブレイン, ナレッジマネジメント]
created: 2026-05-16
updated: 2026-05-16
sources: 1
---

# Obsidian と Claude Code で「JARVIS」を作る（ソース要約）

## 出典

- 元ファイル: `raw/People are building a Real JARVIS in Obsidian with Claude Code. Here's How!.md`
- 原題: "People are building a Real JARVIS in Obsidian with Claude Code. Here's How!"
- 媒体: Medium。著者ハンドル `@shashwatwrites`。
- 取得日: 2026-05-16
- 注: 本文に著者本名・公開日のメタデータは含まれない。

## 概要

[[entities/obsidian|Obsidian]] の Vault と [[entities/claude-code|Claude Code]] CLI だけで、
**ローカル完結の「自律的セカンドブレイン（JARVIS）」**を作る手順記事。AI を「メール書き直し」
程度に使うのは「アーキテクチャが壊れている」とし、JARVIS のように環境に住み、文脈を理解し、
ニーズを先回りするシステムを構築できると主張する。中心命題:

> 整理されたローカル Vault と構造化された Skills を LLM に与えれば、
> それはアイデアを能動的につなぐ自律的セカンドブレインになる。

→ [[concepts/second-brain]]

## 手順（5 ステップ）

1. **Vault アーキテクチャ** — トピックではなく**型**でフォルダを切る。
   `00-INBOX`（摩擦ゼロの投入先）/ `01-CAPTURES`（observations・reactions・patterns・
   questions・numbers）/ `02-CONNECTIONS`（2 件以上の capture から統合した洞察）/
   `03-BRIEFS`（執筆待ちの構造化アウトライン）/ `04-PUBLISHED`（成果指標付きの公開済み）/
   `05-CLAUDE`（知能レイヤー）。→ [[concepts/organize-by-type]]
2. **インフラ層** — Obsidian Community Plugins を 4 つ導入: Templater・Dataview・
   QuickAdd・Obsidian Git。→ [[entities/obsidian]]
3. **システムプロンプト（CLAUDE.md）** — 最重要ファイル。Identity・Vault Structure・
   Voice & Hard Rules・Primary Jobs を書く。「無ければ Claude は盲目、有れば JARVIS」。
   → [[concepts/claude-md]]
4. **中核 Skills を作る** — 反復ワークフローを段階手順のマークダウンで定義。4 スキル:
   `process-inbox`・`weekly-connections`・`generate-brief`・`write-content`。
   → [[concepts/skills]]
5. **毎日の実行ループ** — 朝 20 分のリチュアル（Capture → Process → Connect → Brief）。
   公開後の指標を `04-PUBLISHED` に戻すと、システムは何が刺さるかを学習する。
   → [[concepts/daily-capture-loop]]

## 主張する効果

一度アーキテクチャを組めば、追加の労力なしに**毎日「複利」で賢くなる**。30 日で白紙に
悩まなくなり、6 か月で自分の思考パターンを分析ダッシュボード以上に理解する自律システムに
なる、とする。→ [[concepts/compounding-knowledge]]

## 関連

- このソースが寄与・拡張するテーゼ: [[synthesis]]
- 観察: この記事が説明するパターンは、本 Wiki（`knowledge_wiki`）自体が実装する
  「LLM Wiki」パターンの兄弟にあたる（型で整理・CLAUDE.md をスキーマに・Skills で操作）。
