---
type: concept
tags: [ナレッジマネジメント, セカンドブレイン]
created: 2026-05-16
updated: 2026-05-16
sources: 3
---

# 複利で蓄積する知識

LLM ベースの知識システムの核心的な価値は、**一度アーキテクチャを組めば、追加の労力なしに
毎日「複利」で賢くなる**点にある [[sources/jarvis-obsidian-claude-code]]。
「複利（compounds）」という言い回しは [[entities/andrej-karpathy|Karpathy]] に由来する
[[sources/personal-llm-harness-obsidian]]。

## 主張される効果

- 捕捉・接続・ブリーフ生成を毎日回すと、Vault は日々豊かになる。
- 公開後の指標（インプレッション・ブックマーク等）を `04-PUBLISHED` に戻すと、
  システムは「何が読者に刺さるか」を学習していく。
- 30 日で白紙に悩まなくなり、6 か月で自分の思考パターンを分析ダッシュボード以上に
  理解する自律システムになる、とする。

## 単調増加する価値

[[sources/personal-llm-harness-obsidian]] はこれを「**時間とともに単調増加（monotonic）に
価値を蓄える知識インフラ**」と表現する。30 本目の取り込み記事は過去 5 本と、100 本目は
30 本とつながり、新しい wikilink は将来の検索が辿れる経路になる。各取り込みが
ネットワークを密にし、1〜2 年で「ステートレスなチャットボットでは複製できない認知資産」
になる、とする。

## RAG との対比

これは本 Wiki のスキーマ（`CLAUDE.md`）が掲げる思想と一致する。質問のたびに生ソースから
知識を再発見する RAG には蓄積がない。対して、取り込み時に知識を一度コンパイルして
永続化する方式は、ソースを足すたび・問うたびに豊かになる。
さらに、クエリの良い回答を wiki に書き戻すこと自体も複利を生む——各クエリが次のクエリの
下地になる [[sources/should-you-try-karpathy-llm-wiki]]。詳しい対比は
[[concepts/knowledge-compilation-vs-rag]]。
→ [[concepts/second-brain]]

## 注意（論点）

「複利で賢くなる」「ニーズを先回りする自律システム」という表現は楽観的で、出典は単一の
実践記事。実際の逓減や保守コスト（→ [[concepts/human-review]]）は別途検証が必要。

## 関連

- [[concepts/daily-capture-loop]] — 複利を生む日次の回し方
- [[synthesis]]
