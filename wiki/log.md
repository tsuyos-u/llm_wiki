---
type: overview
tags: [log]
created: 2026-05-16
updated: 2026-05-16
---

# 作業ログ

何をいつ行ったかの追記専用記録。新しいエントリは末尾に追加する。
各エントリの見出しは `## [YYYY-MM-DD] <操作> | <タイトル>` の形式。

`grep "^## \[" wiki/log.md | tail -5` で直近の履歴を確認できる。

---

## [2026-05-16] init | Wiki を作成

LLM Wiki パターンに従ってこのリポジトリを初期化した。
スキーマ（`CLAUDE.md`）、Wiki の足場（`wiki/`）、3 つのスキル
（`/ingest`・`/query`・`/lint`）を整備。ソース層は `raw/`。
まだソースは取り込んでいない。

## [2026-05-16] ingest | Claude Code ベストプラクティス

初のソース取り込み。`raw/Claude Code Best Practices.md`（uxplanet.org の実践記事）。
- 新規: `sources/claude-code-best-practices`
- 新規エンティティ: `entities/claude-code`
- 新規概念 8 件: `concepts/claude-as-junior-engineer`・`claude-md`・`plan-mode`・
  `context-management`・`atomic-tasks`・`skills`・`ai-agents`・`human-review`
- `synthesis.md` に初のテーゼを記述（「成果を決めるのはモデルの能力より人間側の規律」）。
- `overview.md` に主要トピック「Claude Code を使いこなす」を追加、`index.md` を更新。

## [2026-05-16] ingest | Obsidian と Claude Code で JARVIS を作る

2 件目のソース取り込み。`raw/People are building a Real JARVIS in Obsidian with Claude Code...md`
（Medium 記事、著者 @shashwatwrites）。Wiki のスコープを「開発作業」から
「ナレッジシステム構築」へ拡張。
- 新規: `sources/jarvis-obsidian-claude-code`、`entities/obsidian`
- 新規概念 4 件: `concepts/second-brain`・`organize-by-type`・`compounding-knowledge`・
  `daily-capture-loop`
- 既存概念を補強: `concepts/claude-md`（永続システムプロンプトの節を追加）、
  `concepts/skills`（マークダウン方法論・JARVIS の 4 スキルを追加）。
- `synthesis.md` を改訂 — テーゼを「価値は人間が用意する構造で決まる」に一般化し、
  応用領域 A/B を分離。「自律性 vs 検証」のトーンの緊張を新たな論点として明示。
- `overview.md` に領域 B「ナレッジシステム構築」を追加、`index.md` を更新。

## [2026-05-16] query | Claude Code Skills の設計

`/query` で「claude code skills の設計は？」に回答。`concepts/skills` を中心に
2 ソースを引用して回答。内容は既存ページでカバー済みのため新規ページ作成は見送り。

## [2026-05-16] ingest | 個人用 LLM ハーネスを Obsidian で作る

3 件目のソース取り込み。`raw/Building a Complete Personal Harness...md`
（LLM Wiki + 開発者セカンドブレインの実装チュートリアル）。Karpathy の LLM Wiki
パターンを名指しで体系化する、最も中心的なソース。
- 新規ソース: `sources/personal-llm-harness-obsidian`
- 新規エンティティ 2 件: `entities/andrej-karpathy`・`entities/steph-ango`
- 新規概念 8 件: `concepts/llm-wiki-pattern`・`three-zone-architecture`・
  `developer-second-brain`・`adr`・`debrief`・`slash-commands`・`architectural-paths`・
  `agent-security`
- 既存ページ補強 9 件: `entities/obsidian`・`entities/claude-code`・`concepts/skills`・
  `claude-md`・`human-review`・`compounding-knowledge`・`daily-capture-loop`・
  `second-brain`・`organize-by-type`
- `synthesis.md` を改訂 — テーゼに「LLM Wiki パターン」という名称を与え、開発者の知識軸・
  セキュリティ/ガバナンスを追加。「自律性 vs 検証」の論点を「境界づけられた自律」に更新。
  本 Wiki が dev/ ゾーンを持たない点を新たなギャップとして明示。
- `overview.md`・`index.md` を更新。

## [2026-05-16] query | Claude Code Skills のベストプラクティス

`/query` で「claude code skills のベストプラクティス」に回答。`concepts/skills`・
`slash-commands` を中心に 3 ソースから 8 項目を整理。`skills` ページに「ベストプラクティス」
セクションを追加する書き戻しを提案（未実行）。

## [2026-05-16] ingest | SEO プロンプト集（軽量取り込み）

4 件目のソース取り込み。`raw/10 Claude Prompts That Actually Rank You on Google.md`。
ローカル SEO という主テーマ外のドメインのため、ユーザー判断で**軽量取り込み**とした。
- 新規ソース: `sources/claude-seo-prompts`（要約ページのみ）
- 概念ページの新設・`synthesis`/`overview` の更新は行わない。`index` のみ更新。
- 同名重複ファイル `...Obsidian 1.md` は取り込み済みソースとバイト同一のためスキップ
  （ユーザーに削除を推奨）。

## [2026-05-16] lint | 全 31 ページの健全性チェック

全ページを走査。孤立ページ・ハードな矛盾はなし、中心構造は健全と判定。
- 発見: ①`debrief.md` の裸 `[[wikilink]]`（壊れリンク）②`concepts/file-over-app`
  ページ欠落 ③synthesis の「3 ソース」表現が軽微に古い ④`claude-seo-prompts` は
  被リンク 1 件で弱接続 ⑤overview が SEO ソース未掲載。
- 対応: ユーザー判断により ① のみ修正（`[[wikilink]]` をバックティックで囲んだ）。
  ②③ は見送り。
- データの空白: Karpathy 原典 gist・Anthropic 公式ドキュメント等の一次情報、
  MCP の専用ページ、`dev/` ゾーン未実装、シリーズ記事の他 2 本を今後の候補として記録。
- メタ観察: `/ingest` スキルにソース 3 推奨の「実行前に計画提示」ステップが無い。

## [2026-05-16] ingest | Karpathy の LLM Wiki は試す価値があるか

5 件目のソース取り込み。`raw/Should You Actually Try Karpathy's LLM Wiki?.md`
（王樹義による考察エッセイ）。LLM Wiki パターンを Zettelkasten／Memex の系譜に位置づけ、
RAG との違い・記帳コスト・「raw 層は自分の声で」という但し書きを論じる中心的ソース。
- 新規ソース: `sources/should-you-try-karpathy-llm-wiki`
- 新規エンティティ: `entities/hermes`
- 新規概念 5 件: `concepts/knowledge-compilation-vs-rag`・`zettelkasten`・
  `bookkeeping-cost`・`raw-layer-curation`・`traffic-light-principle`
- 既存ページ補強 8 件: `entities/andrej-karpathy`（gist 公開日 2026-04-04）・
  `concepts/llm-wiki-pattern`・`compounding-knowledge`・`human-review`・`agent-security`
  （幻覚のスキーマ層防御）・`claude-md`・`three-zone-architecture`・`organize-by-type`。
- `synthesis.md` を改訂 — 記帳コストと知的系譜を中核に追加。**初の明確な矛盾**を記録:
  raw 層に他人の記事を入れる（ソース 3）か、自分の声だけを入れる（ソース 5）か。
  本 Wiki の raw/ がサードパーティ記事で構成される点を新たなギャップとして明示。
- `overview.md`・`index.md` を更新。
