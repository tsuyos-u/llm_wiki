---
type: concept
tags: [セカンドブレイン, ナレッジマネジメント, claude-code]
created: 2026-05-16
updated: 2026-05-16
sources: 2
---

# 自律的セカンドブレイン

LLM に「整理されたローカル Vault」と「構造化された Skills」を与えると、単なる Q&A 装置を
超え、**アイデアを能動的につなぐ自律的セカンドブレイン**になる、という考え方
[[sources/jarvis-obsidian-claude-code]]。

## 問題意識

AI をメール書き直しや汎用的なコーディング質問にしか使っていないなら「アーキテクチャが
壊れている」。それはユーザーが自分の思考と機械の間の**人間ミドルウェア**を演じている状態。
目指すのは、チャット窓ごしの対話ではなく、環境に住み・文脈を理解し・ニーズを先回りする
システム（記事の比喩で言う JARVIS）。

## 成立条件

[[sources/jarvis-obsidian-claude-code]] は 3 つの構造を要求する:

- **型で整理された Vault** — → [[concepts/organize-by-type]]
- **永続システムプロンプト** — → [[concepts/claude-md]]
- **段階手順の Skills** — → [[concepts/skills]]

これを毎日の[[concepts/daily-capture-loop|実行ループ]]で回すと、知識が
[[concepts/compounding-knowledge|複利で蓄積]]していく。

## この Wiki との関係

本 Wiki（`knowledge_wiki`）が実装する [[concepts/llm-wiki-pattern|LLM Wiki パターン]]は、
このセカンドブレインの一形態。ねらい（蓄積・相互参照・人間は問いに集中）が一致する。
開発者は読書ノートに加え ADR・debrief も同じ Vault に置くとよい
[[sources/personal-llm-harness-obsidian]]。→ [[concepts/developer-second-brain]]

## 関連

- [[concepts/llm-wiki-pattern]]
- [[concepts/developer-second-brain]]
- [[synthesis]]
