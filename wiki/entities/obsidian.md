---
type: entity
tags: [obsidian, 製品, ナレッジマネジメント]
created: 2026-05-16
updated: 2026-05-16
sources: 2
---

# Obsidian

ローカルのマークダウンノートアプリ。ノート群を **Vault**（保管庫）という単位で管理する。
[[sources/jarvis-obsidian-claude-code]] では、[[entities/claude-code]] と組み合わせて
ローカル完結の[[concepts/second-brain|セカンドブレイン]]を作る土台として使われる。

## Community Plugins（ソースが挙げる 4 つ）

Settings > Community Plugins で Safe Mode を解除して導入する:

1. **Templater** — 自動キャプチャ用テンプレートに実ロジックを注入する。
2. **Dataview** — Vault を**クエリ可能なデータベース**に変える。
3. **QuickAdd** — 1 つのショートカットで新規ノートを捕捉する（摩擦ゼロの捕捉）。
4. **Obsidian Git** — Vault 全体を 1 時間ごとに GitHub へ自動バックアップする。

## ネイティブ機能（ソース 3 より）

[[sources/personal-llm-harness-obsidian]] は Obsidian の標準機能にも触れる:

- **Bases** — v1.9.10 で導入されたネイティブのデータベース層（`.base` ファイル）。
- **Canvas** — 無限ホワイトボード。オープンな JSON 形式。
- **obsdmd** — 公式 CLI。Vault を開く・プラグイン導入・コマンド実行・デイリーノート操作を
  ターミナルから行える。
- **Local REST API プラグイン** — ローカル HTTPS エンドポイントを公開し、MCP 経由で
  エージェントに Obsidian 専用機能を使わせる土台（→ [[concepts/architectural-paths]] の Path 2）。

CEO は [[entities/steph-ango|Steph Ango]]。同氏の公式スキル `kepano/obsidian-skills` が
Claude に Obsidian 構文（wikilink・callout・frontmatter 等）を教える。→ [[concepts/skills]]

## この Wiki との関係

本 Wiki も Obsidian で開くことを想定している（wikilink・グラフビュー・Dataview 互換の
フロントマター）。Obsidian は「LLM が編集し、人間が閲覧する」運用の閲覧側 IDE にあたる。

## 関連

- [[concepts/organize-by-type]] — Vault をどう構成するか
- [[synthesis]]
