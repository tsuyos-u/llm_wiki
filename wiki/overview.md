---
type: overview
tags: [overview]
created: 2026-05-16
updated: 2026-05-16
sources: 4
---

# 概要（Overview）

この Wiki のトップレベルの入口。ソースが増えるにつれ、主要トピックへの
案内図（目次）としてここを育てていく。

## この Wiki について

リサーチ／深掘り用のナレッジベース。現時点のテーマは **Claude Code の活用法**で、
2 つの応用領域に分かれる。共通する主張は `[[synthesis]]` を参照。

## A. 開発作業で Claude Code を使いこなす

- [[entities/claude-code]] — 対象プロダクトの入口
- メンタルモデル: [[concepts/claude-as-junior-engineer]]
- 作法: [[concepts/plan-mode]] / [[concepts/context-management]] /
  [[concepts/atomic-tasks]] / [[concepts/claude-md]]
- 自動化: [[concepts/skills]] / [[concepts/slash-commands]] / [[concepts/ai-agents]]
- 品質: [[concepts/human-review]]

## B. Claude Code でナレッジシステムを構築する

- 中核パターン: [[concepts/llm-wiki-pattern]]（＝ [[concepts/knowledge-compilation-vs-rag|RAG ではなくコンパイル]]、
  解く問題は [[concepts/bookkeeping-cost]]、系譜は [[concepts/zettelkasten]]）
- アーキテクチャ: [[concepts/three-zone-architecture]] / [[concepts/organize-by-type]] /
  [[concepts/raw-layer-curation]]
- 知識の 2 軸: [[concepts/second-brain]]（読書）/ [[concepts/developer-second-brain]]（開発）
  — 後者の中身: [[concepts/adr]] / [[concepts/debrief]]
- 構成要素: [[concepts/claude-md]] / [[concepts/skills]] / [[concepts/slash-commands]] /
  [[concepts/architectural-paths]]
- 運用: [[concepts/daily-capture-loop]] / [[concepts/compounding-knowledge]]
- 土台・実装: [[entities/obsidian]] / [[entities/hermes]]

## 横断テーマ: ガバナンスと役割分担

- [[concepts/agent-security]] — git・allowed-tools・幻覚・プロンプトインジェクション防御
- [[concepts/human-review]] — 計画ゲートと検証
- [[concepts/traffic-light-principle]] — 緑／黄／赤で外注の可否を分ける

## 主な人物

- [[entities/andrej-karpathy]] — LLM Wiki パターンの提唱者
- [[entities/steph-ango]] — Obsidian CEO、公式スキルと「file over app」

## ナビゲーション

- [[index]] — 全ページのカタログ
- [[synthesis]] — 現時点のテーゼと論点
- [[log]] — 作業の時系列
