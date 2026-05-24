---
type: concept
tags: [llm-wiki, ナレッジマネジメント, 中核論点]
created: 2026-05-16
updated: 2026-05-16
sources: 1
---

# 記帳コスト — Wiki 失敗の真因

[[concepts/llm-wiki-pattern|LLM Wiki]]パターンの中核にある主張
[[sources/should-you-try-karpathy-llm-wiki]]:

> 知識ベースを維持する grunt work は、読書や思考ではなく**記帳（bookkeeping）**にある——
> 分類・採番・相互参照の更新・索引の構築。

## 過去の Wiki が失敗した理由

この機械的な記帳コストは、wiki が大きくなるほど制御不能に膨らむ。維持の負担が価値の増加を
追い越し、人はやがて wiki を放棄する。これが「作っても使わない」知識資産の負債化の真因。

## LLM が変えたこと

LLM はこの記帳の大半を肩代わりでき、1 回の取り込みで十数ページの相互参照を一気に更新できる。
機械的コストが潰れた結果、**wiki という形式が再び成立可能になった**。Karpathy のパターンは
「魔法」ではなく、伝統的 wiki が決して破れなかったボトルネックを LLM に降ろしたもの。

## 80% と 20%

知識を機械可読・将来の自分が見つけられる状態にする作業のうち、

- **約 80%** — 分類・採番・索引・相互参照。思考に直接寄与しない純粋に機械的な労働。LLM が担う。
- **約 20%** — 何を読むか・何を残すか・どちらを信じるか・permanent card 化に値するかの
  価値判断。これは外注できない。→ [[concepts/traffic-light-principle]]

「記帳と思考はきれいに分けられる」は単純化で、リンクを張る判断自体に思考が含まれる。
LLM Wiki はその「接続レベルの思考」の一部も担うため、人間はレビュー段階でそれを取り戻す
必要がある。

## 関連

- [[concepts/zettelkasten]] — Luhmann が手作業で払っていた記帳コスト
- [[concepts/compounding-knowledge]]
- [[synthesis]]
