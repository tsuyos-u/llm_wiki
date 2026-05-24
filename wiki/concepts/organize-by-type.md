---
type: concept
tags: [ナレッジマネジメント, vault, 設計]
created: 2026-05-16
updated: 2026-05-16
sources: 3
---

# トピックでなく「型」で整理する

ノート整理で最もよくある誤りは**トピック別**に整理すること。「マーケティング」フォルダと
「心理学」フォルダを分けると、その中のアイデアは決して交わらない。代わりに**型（type）で
整理**すると、ドメインを越えてアイデアが衝突・接続する [[sources/jarvis-obsidian-claude-code]]。

## JARVIS の Vault 構成（型ベースの具体例）

- `00-INBOX/` — 摩擦ゼロの投入先。生のキャプチャはまずここへ。
- `01-CAPTURES/` — 型別のサブフォルダ:
  `observations`（気づき）/ `reactions`（率直な反応）/
  `patterns`（異なる領域に現れる同じ原理）/ `questions`（本当に答えを知らないこと）/
  `numbers`（具体的な数値データ）。
- `02-CONNECTIONS/` — 2 件以上の capture から統合した洞察。
- `03-BRIEFS/` — 執筆待ちの構造化アウトライン（プロダクションキュー）。
- `04-PUBLISHED/` — 成果指標を付けた公開済みアーカイブ。
- `05-CLAUDE/` — 知能レイヤー（`CLAUDE.md`・`skills/`・`context/`）。

番号接頭辞は情報の**流れ**（捕捉 → 接続 → ブリーフ → 公開）も表す。

## 本 Wiki との対応

本 Wiki も型で整理されている（`sources/` `entities/` `concepts/`）。「型で整理」は
[[concepts/second-brain]] 成立の前提条件の 1 つ。

書き込み権限まで含めて型分けを徹底したものが [[concepts/three-zone-architecture]]
（raw / wiki / dev のゾーン分離）[[sources/personal-llm-harness-obsidian]]。

「階層でなくネットワークで」という発想自体は新しくない。Luhmann の
[[concepts/zettelkasten|Zettelkasten]] は 1950 年代からトピックの階層分類を明示的に拒否し、
番号とリンクでカードを結んだ [[sources/should-you-try-karpathy-llm-wiki]]。

## 関連

- [[entities/obsidian]] — Vault を置く場所
- [[concepts/three-zone-architecture]] — 権限つきの型分離
- [[concepts/zettelkasten]] — 階層を捨ててネットワークで整理した古典
- [[synthesis]]
