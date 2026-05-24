---
type: concept
tags: [llm-wiki, raw, キュレーション, 論点]
created: 2026-05-16
updated: 2026-05-16
sources: 1
---

# raw 層のキュレーション — 「自分の声」を入れる

[[concepts/llm-wiki-pattern|LLM Wiki]]パターンの、整った説明では見落としやすい但し書き
[[sources/should-you-try-karpathy-llm-wiki]]:

> このパラダイムが本当に効くかは、**raw 層に何を入れるか**に大きく依存する。

## 落とし穴

「クリップした Web ページ・読んだ PDF・他人の論文ノートを全部 `raw/` に放り込めばいい」と
考えがちだが、それで compiled される wiki は **「他人の見解の構造化された集約」**になる。
整然として網羅的だが、**自分の声ではない**——「世界の知識の薄めた版」。

## 著者の選択

ソースの著者は逆を行く。`raw/` に置くのは**自分が消化したものだけ**——自著 234 記事
（書き上げた成果）と GetNote の個人ノート 1,789 件（日々の思考の素材）。いずれも自分の声。
外部のクリップ記事や第三者の論文抜粋は入れない。狙いは wiki を
**「自分の思考の地図」**にすること。外部情報は AI 経由でいつでも得られるので、貴重な
wiki 空間に溜め込む必要はない、とする。

## 本 Wiki にとっての論点

この基準は本 Wiki（`knowledge_wiki`）に直接刺さる。本 Wiki の `raw/` はサードパーティの
ブログ記事（Claude Code Best Practices、JARVIS 記事など）で構成されている。ソース 5 の
基準では、これは「自分の声」ではなく「他人の見解の集約」にあたる。また
[[sources/personal-llm-harness-obsidian|ソース 3]]はクリップ記事を `raw/` に入れる例を
明示しており、**両ソースは raw 層に何を入れるべきかで対立する**。
→ [[synthesis]] の論点を参照。

## 関連

- [[concepts/zettelkasten]] — permanent note は自分の思考の産物であるべき
- [[concepts/traffic-light-principle]] — 中核は外注できない
- [[synthesis]]
