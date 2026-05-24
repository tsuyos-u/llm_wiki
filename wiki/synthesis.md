---
type: synthesis
tags: [synthesis, thesis, claude-code, llm-wiki]
created: 2026-05-16
updated: 2026-05-16
sources: 4
---

# 統合（Synthesis）— 進化するテーゼ

この Wiki の中核。取り込んだすべてのソースを踏まえた、現時点での理解・主張・論点。
ソースを取り込むたびに、ここのテーゼを**補強・反証・改訂**する。

## 現在のテーゼ

**Claude Code の価値は、モデルの能力そのものより、人間が用意する「構造」で決まる。
そして、その構造には既に名前と定型がある——[[concepts/llm-wiki-pattern|LLM Wiki パターン]]。**

テーゼを支える 4 つのソースは出発点が異なる——開発作業の効率化
[[sources/claude-code-best-practices]]、個人のセカンドブレイン
[[sources/jarvis-obsidian-claude-code]]、両者を統合する実装チュートリアル
[[sources/personal-llm-harness-obsidian]]、そして Karpathy のパターンを論じる考察エッセイ
[[sources/should-you-try-karpathy-llm-wiki]]——が、同じ構造に収束する。
（5 件目の [[sources/claude-seo-prompts]] は主テーマ外のため本テーゼには算入しない。）

## なぜ「構造」が効くのか

知識ベース維持の真のボトルネックは、読書や思考ではなく**機械的な
[[concepts/bookkeeping-cost|記帳コスト]]**（分類・採番・相互参照・索引）。過去の wiki は
このコストが成長とともに制御不能に膨らんで失敗してきた。LLM がその大半を肩代わりできる
ようになり、wiki という形式が再び成立した。これは新発明ではなく、Luhmann の
[[concepts/zettelkasten|Zettelkasten]]（1950 年代〜）や Bush の Memex（1945）という
**70 年来の系譜の自動化**である。

RAG との本質的な違い（毎クエリの再発見 vs 書き込み時のコンパイル）は
[[concepts/knowledge-compilation-vs-rag]] を参照。

## 価値を生む「構造」の要素

- **スキーマ層** — [[concepts/claude-md|CLAUDE.md / SCHEMA.md]] を運用ルール（Zone 0）にする。
- **ゾーン分離** — [[concepts/three-zone-architecture|3 ゾーン]]（raw / wiki / dev）で
  書き込み権限を物理的に分け、[[concepts/organize-by-type|型で整理]]する。
- **操作の資産化** — [[concepts/skills|Skill]]・[[concepts/slash-commands|Slash コマンド]]・
  [[concepts/ai-agents|エージェント]]でワークフローを再利用・自動化する。
- **2 つの知識軸を同居** — [[concepts/second-brain|セカンドブレイン]]＋
  開発の意思決定（[[concepts/developer-second-brain|ADR・debrief]]）。
- **規律ある運用** — 入力を絞り（[[concepts/context-management]]）、小さく区切り
  （[[concepts/atomic-tasks]]）、先に計画する（[[concepts/plan-mode]]）。
- **検証とガバナンスを仕組み化** — [[concepts/human-review|計画ゲート]]・
  [[concepts/agent-security|多層防御]]・[[concepts/traffic-light-principle|信号機の原則]]。

その効果は[[concepts/compounding-knowledge|複利で蓄積]]し、知識ベースは時間とともに
価値を増す。

## 2 つの応用領域

- **A. 開発作業を使いこなす** — [[sources/claude-code-best-practices]]。
  Claude を [[concepts/claude-as-junior-engineer|junior〜mid エンジニア]]と捉える。
- **B. ナレッジシステム（LLM Wiki）を構築する** — [[sources/jarvis-obsidian-claude-code]]、
  [[sources/personal-llm-harness-obsidian]]、[[sources/should-you-try-karpathy-llm-wiki]]。
  本 Wiki 自体が領域 B の実装。

## 主要な論点・矛盾

- **【矛盾】raw 層に何を入れるか** — 取り込み済みソース間で初めて明確な対立が出た。
  [[sources/personal-llm-harness-obsidian]] はクリップした他人の記事を `raw/` に入れる例を
  示す。[[sources/should-you-try-karpathy-llm-wiki]] は逆に、`raw/` には**自分が消化した
  もの（自分の声）だけ**を入れよ、さもなくば wiki は「他人の見解の構造化された集約」に
  堕ちる、とする。**この対立は本 Wiki に直接刺さる**——本 Wiki の `raw/` はサードパーティ
  記事で構成されており、ソース 5 の基準では「自分の思考の地図」になっていない。
  → [[concepts/raw-layer-curation]]
- **自律性 vs 検証の緊張** — [[concepts/traffic-light-principle|信号機の原則]]で整理がついた:
  自律は緑ゾーン（要約・索引・リンク）に限られ、赤ゾーン（中核事実・価値判断・最終
  サインオフ）は外注厳禁。「境界づけられた自律（bounded autonomy）」で安定。
- 「コンテキストの量も質を下げる」の具体的な閾値はどこか。

## 未解決の問い

- **Karpathy 原典 gist が未取り込み** — `llm-wiki.md`（2026-04-04 公開）。現状テーゼを
  支える 4 ソースはすべて二次情報（ブログ／チュートリアル／エッセイ）。一次資料の取り込みが
  望ましい。Anthropic 公式の Claude Code ドキュメントも同様。
- **本 Wiki 自体のギャップ**: ① `dev/` ゾーン未実装 ② `raw/` が「自分の声」でなく
  他人の記事で構成されている（上記の矛盾）。
- `/ingest` スキルにソース 3 推奨の「実行前に計画提示」ステップが無い（メタな不整合）。

## 関連ページ

- [[overview]] — Wiki 全体の入口
- [[index]] — 全ページのカタログ
