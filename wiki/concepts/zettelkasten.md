---
type: concept
tags: [zettelkasten, ナレッジマネジメント, 系譜]
created: 2026-05-16
updated: 2026-05-16
sources: 1
---

# Zettelkasten — LLM Wiki の 70 年前のいとこ

社会学者 Niklas Luhmann が 1950 年代から実践したカード式ノート術。生涯で約 90,000 枚の
カードを書き、500 以上の著書・論文を発表した。[[sources/should-you-try-karpathy-llm-wiki]]
は [[concepts/llm-wiki-pattern|LLM Wiki]]を、まったく新しい発明ではなく
**「70 年以上実践されてきた方法の自動化版」**と位置づける。

## LLM Wiki との 4 つの一致

Luhmann の 1981 年論文 *Kommunikation mit Zettelkästen* の設計思想は、Karpathy の
2026 年の gist と驚くほど一致する:

1. **クエリ時のその場合成を拒否** — 蓄積を優先する。
2. **コンパイル優先** — permanent note 自体が「考え抜かれた compiled product」。
3. **階層を拒否** — トピックの階層分類をせず、番号とリンクでカードをネットワーク化する。
   後の研究者 Schmidt は、Luhmann の実際のナビは番号でなく**索引ページ**だったと指摘——
   これは `index.md` を入口にする Karpathy の発想と重なる。→ [[concepts/organize-by-type]]
4. **システムを「対話相手」とみなす** — ある量に達するとカード集が予期せぬ接続を surface し、
   **システムが人に教え返す**。Karpathy の「複利で増える成果物」と同じこと。
   → [[concepts/compounding-knowledge]]

## LLM Wiki が肩代わりするもの

Luhmann は人生の大半を Zettelkasten との格闘（採番・相互参照・索引維持）に費やしたと
自認した。LLM Wiki はこの[[concepts/bookkeeping-cost|記帳コスト]]を潰す。ただし
**思考を生む 20%**（何を permanent note に昇格させるかの価値判断、Sönke Ahrens
『How to Take Smart Notes』が説く読書・思考・執筆の統合）は外注できない。

## 含意

LLM Wiki は「Zettelkasten を捨てる」話ではなく、**Luhmann のような専業学者でなくても
誰もが Luhmann の方法を実行できるようにする**もの。さらに古い系譜として Vannevar Bush の
Memex（1945）もある [[sources/should-you-try-karpathy-llm-wiki]]。

## 関連

- [[concepts/llm-wiki-pattern]]
- [[concepts/raw-layer-curation]] — permanent note を「自分の声」に保つこと
- [[synthesis]]
