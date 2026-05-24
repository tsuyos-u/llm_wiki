---
type: concept
tags: [llm-wiki, ナレッジマネジメント, アーキテクチャ]
created: 2026-05-16
updated: 2026-05-16
sources: 2
---

# LLM Wiki パターン

[[entities/andrej-karpathy|Karpathy]] が 2026-04-04 に `llm-wiki.md` gist として公開した、
**エージェントが保守する個人知識ベース**のパターン [[sources/personal-llm-harness-obsidian]]
[[sources/should-you-try-karpathy-llm-wiki]]。本 Wiki（`knowledge_wiki`）自体がこの実装にあたる。

## 中心アイデア

質問のたびに生ソースから知識を再発見する RAG と異なり、LLM Wiki は**ソースを取り込む
時点で知識を一度コンパイル**し、相互リンク済みのマークダウンページ群に永続化する。
人間はキュレーションと問いに集中し、エージェントが要約・相互参照・索引付け・整合性維持を担う。
RAG との本質的な違いは [[concepts/knowledge-compilation-vs-rag]] を参照。

## なぜ「今」成立したか

過去の wiki が失敗したのは、相互参照・索引などの[[concepts/bookkeeping-cost|機械的な記帳
コスト]]が成長とともに制御不能に膨らんだから。LLM がその大半を肩代わりできるようになり、
wiki という形式が再び成立した [[sources/should-you-try-karpathy-llm-wiki]]。これは
[[concepts/zettelkasten|Luhmann の Zettelkasten]]（1950 年代〜）や Vannevar Bush の
Memex（1945）の系譜に連なる発想で、新発明ではない。

## レイヤー構成

Karpathy の 3 レイヤーモデル（生ソース／合成 Wiki／スキーマ）が原型。
[[sources/personal-llm-harness-obsidian]] はこれを
[[concepts/three-zone-architecture|3 ゾーン＋スキーマ層]]に拡張した。

## 性質

- ソースを足すたび・問うたびに豊かになり、価値が[[concepts/compounding-knowledge|複利で蓄積]]する。
- マークダウンの git リポジトリなので、版管理・分岐・差分レビューが無料で付く。
- [[entities/obsidian|Obsidian]] で開けばグラフビューで知識の形が見える。

## 3 つの中核操作

[[sources/should-you-try-karpathy-llm-wiki]] は実運用を 5 ステップにまとめる: ①3 層骨格を
作る → ②スキーマを生成する → ③**取り込み**（ingest）→ ④**クエリ**し良い回答を書き戻す
→ ⑤**lint** で定期健康チェック。③④⑤が Karpathy の 3 つの中核操作で、本 Wiki の
`/ingest`・`/query`・`/lint` に対応する。

## 関連

- [[concepts/knowledge-compilation-vs-rag]] — RAG との違い
- [[concepts/bookkeeping-cost]] — このパターンが解く本質的問題
- [[concepts/zettelkasten]] — 知的系譜（Luhmann）
- [[concepts/second-brain]] — LLM Wiki はセカンドブレインの中核実装
- [[concepts/organize-by-type]] — ページを型で整理する
- [[synthesis]]
