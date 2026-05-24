---
type: concept
tags: [llm-wiki, ガバナンス, レビュー, 役割分担]
created: 2026-05-16
updated: 2026-05-16
sources: 1
---

# 信号機の原則 — どこまで AI に任せるか

[[concepts/llm-wiki-pattern|LLM Wiki]]の運用で、どの作業を LLM に外注し、どれを人間が
握るかを 3 つのゾーンで分ける原則 [[sources/should-you-try-karpathy-llm-wiki]]。

## 3 つのゾーン

- **緑（完全に外注可）** — 要約生成・索引更新・リンク補完・整形・孤立ページ検査。
  コンパイルパイプラインの大半。黙って走らせてよい。
- **黄（人間と LLM が組む）** — 矛盾の裁定・概念の統合・廃止（deprecation）の判断。
  週次の [[concepts/agent-security|lint]] で人間が腰を据えて一緒に歩く。
- **赤（外注厳禁）** — 中核事実の記述・価値判断・最終サインオフ。ここを外注した瞬間、
  wiki は「自分の声」という核心的特徴を失い、汎用知識の二次的な焼き直しに堕ちる。
  → [[concepts/raw-layer-curation]]

## 認知のハンドシェイク

LLM Wiki のパラダイムがどれだけ新しくても、**「認知のハンドシェイク」の鉄則**は変わらない。
人は「写字生（scribe）」から「レビュアー」へ昇格するが、完全に手を引く者にはなれない。
むしろ——**緑ゾーンで AI が担うほど、赤ゾーンでの人間の判断が重要になる**。
この心構えを内面化しないと、走り出した wiki も次第に針路を外れる。

## 位置づけ

これは [[concepts/human-review]]（人間が検証者であり続ける）と
[[concepts/bookkeeping-cost]]（80% は機械的・20% は思考）を、運用ルールに落とした形。
synthesis の論点「[[synthesis|境界づけられた自律]]」とも一致する。

## 関連

- [[concepts/human-review]]
- [[synthesis]]
