---
type: concept
tags: [セカンドブレイン, 開発, ナレッジマネジメント]
created: 2026-05-16
updated: 2026-05-16
sources: 1
---

# 開発者のセカンドブレイン（dev/ ゾーン）

[[concepts/llm-wiki-pattern|LLM Wiki]]（読んだ記事・本の「第二の記憶」）だけでは、
開発者にとって不十分——というのが [[sources/personal-llm-harness-obsidian]] の出発点。
開発者には**もう 1 つの知識軸**があり、同じ Vault に同居させるべきとする。

## dev/ ゾーンが扱うもの

- **ADR**（アーキテクチャ決定記録）→ [[concepts/adr]]
- **debrief**（インシデント／ポストモーテム）→ [[concepts/debrief]]
- プロジェクトノート、再利用スニペット、技術読書ノート

## なぜ同じ Vault に置くか

Vault を 2 つに分けると「RAG の論文を読んだ」と「プロジェクト X の ADR-007 で pgvector を
選んだ」の**相互参照が失われる**。逆に規律なく混ぜると荒れる。解決策が
[[concepts/three-zone-architecture|3 ゾーン構成]]——`wiki/`（エージェント自律）とは別に
`dev/`（人間が主導、エージェントは co-pilot）を物理的に分ける。

## 協働モデル

`dev/` では人間が ADR を下書きし、エージェントが言い回しの改善・関連 ADR の発見・
wikilink の提案を行う。受理済み ADR の無断編集は禁止 [[sources/personal-llm-harness-obsidian]]。
→ [[concepts/human-review]]

## 関連

- [[concepts/second-brain]]
- [[synthesis]]
