---
type: entity
tags: [ツール, llm-wiki, エージェント]
created: 2026-05-16
updated: 2026-05-16
sources: 1
---

# Hermes

[[sources/should-you-try-karpathy-llm-wiki]] の著者 王樹義が使う AI アシスタント／
エージェント。内部に **`llm-wiki` ワークフロー**を持ち、これが
[[entities/andrej-karpathy|Karpathy]] の `llm-wiki.md` gist の**すぐ使える実装**にあたる。

## 役割

- 3 層ディレクトリ骨格の初期化、`SCHEMA.md` の自動生成、ソース取り込み、ページのコンパイル、
  `index.md`/`log.md` の更新、lint チェックまでを一気通貫で実行する。
- 著者は「コードを 1 行も書かず、ページを手で 1 枚も作っていない」とする。人間の責務は
  「判断」と「サインオフ」、実行は Hermes 側。→ [[concepts/traffic-light-principle]]

## 位置づけ

[[entities/claude-code|Claude Code]] のスキル／slash コマンドや、`claude-obsidian`
プラグインと同様、[[concepts/llm-wiki-pattern|LLM Wiki パターン]]を実際に走らせる
**実装の 1 つ**。パターンはツールに依存しない（Telegram から操作する例が示される）。

## 関連

- [[concepts/llm-wiki-pattern]]
- [[synthesis]]
