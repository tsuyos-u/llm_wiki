---
type: concept
tags: [claude-code, obsidian, アーキテクチャ, mcp]
created: 2026-05-16
updated: 2026-05-16
sources: 1
---

# エージェントを Vault につなぐ 3 経路

[[entities/claude-code|Claude Code]] を [[entities/obsidian|Obsidian]] Vault に物理的に
接続する方法は、2026 年時点で 3 つあり、それぞれにトレードオフがある
[[sources/personal-llm-harness-obsidian]]。

## Path 1 — 直接ファイルシステム＋公式スキル（推奨スタート）

Claude Code はマシン上の 1 プロセス。Vault フォルダでターミナルを開き `claude` を起動、
`.md` を直接読み書きする。[[entities/steph-ango|Steph Ango]] の公式スキルで Obsidian の
ネイティブ構文を扱えるようにする。5 分で構築、オフライン可、Obsidian を開く必要なし。

## Path 2 — MCP（Local REST API プラグイン経由）

Obsidian に「Local REST API」プラグインを入れ、ローカル HTTPS エンドポイントを公開し、
MCP サーバ（`mcpvault` 等）を構成する。**利点**: グラフビュー・Dataview クエリ・
パレットコマンドなど Obsidian 専用機能にアクセスできる。**代償**: Obsidian を起動して
おく必要、自己署名証明書、プラグイン v3.6.x にファイルを静かに上書きしうるデータ消失の
バグ報告（issue #237）。

## Path 3 — `claude-obsidian`（パッケージ済みプラグイン）

マーケットプレイス経由で入れる Claude Code プラグイン。7 スキル＋4 slash コマンド同梱で
1 コマンドで動く。**代償**: 作者の設計判断（フォルダ構成・命名・フロー）を引き継ぎ、
第三者の保守に依存。後からのカスタマイズが難しい。

## 推奨

Path 1 から始める——壊れたとき自分でデバッグでき、最も可搬（スキルは Codex CLI・
Cursor・Gemini CLI でも動く）。Dataview クエリ実行などの限界に当たったら Path 2 へ進化。

## 関連

- [[concepts/three-zone-architecture]]
- [[synthesis]]
