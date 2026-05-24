---
type: concept
tags: [llm-wiki, rag, ナレッジマネジメント, 比較]
created: 2026-05-16
updated: 2026-05-16
sources: 1
---

# 知識のコンパイル vs RAG（検索）

[[concepts/llm-wiki-pattern|LLM Wiki]]と素朴な RAG はどちらも「知識を LLM に話させる」
方法だが、本質が異なる [[sources/should-you-try-karpathy-llm-wiki]]。

## 素朴な RAG

文書を chunk に分割 → ベクトル化 → ベクトル DB に格納。質問のたびに関連 chunk を数個
取り出してプロンプトに詰める。前処理（chunk・embedding）はするが、それは**理解を蓄積しない**。
毎クエリが断片を再構成し、ゼロから計算を焼く。

## 知識のコンパイル（LLM Wiki）

作業の大半を**「書き込み時（write-time）」**に移す。新ソース取り込みのたびに LLM が十数ページを
更新し、新情報を既存と編み込み、相互リンクを張り、索引を更新する。

> **RAG は毎クエリをゼロから再発見する。LLM Wiki は育ち続ける「生きた成果物」を作る。**

## 比喩（ソースより）

- **RAG** — 炒め物が食べたいたびに、生の鶏肉・野菜・調味料を冷蔵庫から出して一から調理する。
- **LLM Wiki** — 下味済みの肉・煮込んだ出汁・刻んだ薬味が準備済みで、調理時は組み立てるだけ。

「考え抜く」作業の大半が事前に済んでおり、成果物は長期保守・バージョン管理ができる。

## 含意

ベクトル DB は**最適化であって出発点ではない**。中規模の wiki なら `index.md` の一行要約
ナビで十分で、RAG インフラは必須でない。素材が wiki の手に余るほど増えたら後から足せる
[[sources/should-you-try-karpathy-llm-wiki]]。

## 関連

- [[concepts/compounding-knowledge]] — コンパイル方式が複利を生む理由
- [[concepts/bookkeeping-cost]] — 書き込み時に何が起きているか
- [[synthesis]]
