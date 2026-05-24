---
type: source
tags: [claude-code, obsidian, llm-wiki, セカンドブレイン, チュートリアル, セキュリティ]
created: 2026-05-16
updated: 2026-05-16
sources: 1
---

# 個人用 LLM ハーネスを Obsidian で作る（ソース要約）

## 出典

- 元ファイル: `raw/Building a Complete Personal Harness LLM Wiki + Developer's Second Brain in Obsidian.md`
- 原題: "Building a Complete Personal Harness — LLM Wiki + Developer's Second Brain in Obsidian"
- 形式: ハンズオンのステップバイステップ・チュートリアル（記事シリーズの第 2 回）
- 取得日: 2026-05-16
- 注: 著者名・公開日・記事 URL は本文に含まれない。本文中に "Roan" という人物名が
  登場するが、著者と同一かは不明。

## 概要

[[entities/andrej-karpathy|Karpathy]] の[[concepts/llm-wiki-pattern|LLM Wiki パターン]]と、
開発者の「セカンドブレイン」（ADR・debrief・projects）を、**1 つの Obsidian Vault に
統合する**実装チュートリアル。「午後ひとつでセットアップ、あとは永遠に動く」。

重要な設計判断: 多くのチュートリアルは LLM Wiki（読んだ記事・本の「第二の記憶」）
だけを作るが、開発者には**もう 1 つの知識軸**——アーキテクチャ決定（ADR）・インシデント
debrief・スニペット・技術読書ノート——が必要。Vault を分けると相互参照を失い、規律なく
混ぜると荒れる。本記事は両軸を**物理的なゾーン分離**で 1 Vault に同居させる。
→ [[concepts/developer-second-brain]]

## Part 1 — 3 ゾーン（混ぜない）

Karpathy の 3 レイヤーモデルを「3 ゾーン＋スキーマ層」に拡張する。
→ [[concepts/three-zone-architecture]]

- **Zone 0 — スキーマ（`CLAUDE.md`）**: 毎セッション読まれる運用ルール。誰がどこに
  書けるか、wikilink 規約、取り込み規則を定義。→ [[concepts/claude-md]]
- **Zone 1 — `raw/`（人間がキュレート、不変）**: ソース素材。エージェントは**読むだけ**。
- **Zone 2 — `wiki/`（エージェントが保守）**: 概念・エンティティ・統合・索引。
  人間は手で編集しない。
- **Zone 3 — `dev/`（人間＋エージェントの協働）**: ADR・debrief・プロジェクト・スニペット。
  人間が主導しエージェントは co-pilot。

物理分離は美観でなく**機能**。`CLAUDE.md` が「raw/ は読取専用、wiki/ は読み書き、
dev/ は承認付き書き込み」と定めれば、それがエージェントの運用ポリシーになる。

## Part 2 — 3 つの接続経路

エージェントを Vault に物理的につなぐ 3 経路。→ [[concepts/architectural-paths]]

- **Path 1 — 直接ファイルシステム＋公式スキル（推奨スタート）**
- **Path 2 — MCP（Local REST API プラグイン経由）**
- **Path 3 — `claude-obsidian`（パッケージ済みプラグイン）**

## Part 3 — セットアップ

- Vault 構成を `mkdir` で作成し `git init`。`.gitignore` で per-user 状態を除外。
- **[[entities/steph-ango|Steph Ango]] の公式スキル**（`kepano/obsidian-skills`）を導入:
  `obsidian-markdown`・`obsidian-bases`・`json-canvas`・`obsidian-cli`・`defuddle`。
  これが無いと Claude は wikilink でなく標準 Markdown リンクを書き、グラフが空になる。
  → [[concepts/skills]]
- ルート `CLAUDE.md` を作成（ゾーン規約・wikilink/frontmatter 規約・取り込みワークフロー・
  **厳格な制限**）。→ [[concepts/claude-md]]
- `dev/` 用のカスタムスキル `adr-writing`・`debrief-writing` を作成。
  → [[concepts/adr]]、[[concepts/debrief]]
- カスタム slash command `/wiki-ingest`・`/wiki-query` を作成。
  → [[concepts/slash-commands]]

## Part 4–6 — 運用例

- **取り込み**（Part 4）: `/wiki-ingest <URL>` → `defuddle` で本文抽出 → `raw/clippings/`
  に保存 → 概念 3〜7・エンティティ 1〜3 を特定 → **計画を提示して承認を待つ** → 実行・報告。
- **dev 側**（Part 5）: 「研究 → ベンチマーク → 決定 → 文書化」が ADR として永続化され、
  raw/・wiki/・dev/ を横断して相互参照される。受理済み ADR は不変。
- **デイリーノート**（Part 6）: `raw/daily/` に置く（常に raw/）。週次でエージェントに
  統合させ、wiki の概念候補や ADR への接続を抽出する。→ [[concepts/daily-capture-loop]]

## Part 7 — セキュリティとガバナンス

→ [[concepts/agent-security]]。git によるバージョニングを安全網に、slash command の
`allowed-tools` で権限を最小化、外部ソース経由のプロンプトインジェクションには多層防御、
「実行前に計画を提示」が人間のゲート。

## Part 8 — 進化

Path 2 への移行、学術研究用スキル、チームでのスキル共有、セッション開始フックなど。

## 主張

これは「生産性ツール」ではなく、**時間とともに単調増加（monotonic）に価値を蓄える知識
インフラ**。30 本目の記事は過去 5 本と、100 本目は 30 本とつながる。
→ [[concepts/compounding-knowledge]]

## 関連

- このソースが大きく補強・拡張するテーゼ: [[synthesis]]
- 観察: 本 Wiki（`knowledge_wiki`）はこの記事が説明する LLM Wiki パターンの実装。
  ただし現状は raw/・wiki/ の 2 ゾーンのみで、`dev/` ゾーンは持たない。
