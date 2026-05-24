---
type: concept
tags: [ワークフロー, セカンドブレイン, ルーティン]
created: 2026-05-16
updated: 2026-05-16
sources: 2
---

# 毎日の実行ループ（朝 20 分のリチュアル）

[[concepts/second-brain|セカンドブレイン]]を機械的に回すための日次ワークフロー
[[sources/jarvis-obsidian-claude-code]]。ターミナルで Vault に `cd` し、`claude` を起動して行う。

## 20 分の朝のリチュアル

1. **Capture（5 分）** — 生の思考・音声書き起こし・数値を `00-INBOX/` に投入。摩擦ゼロ。
2. **Process（5 分）** — Claude に「process my inbox」。生のメモを研ぎ、正しい場所へ整理させる。
3. **Connect（5 分）** — 「直近のキャプチャと過去 14 日の Vault に強い接続はあるか？」と問う。
   ここが「魔法」が起きる箇所。
4. **Brief（5 分）** — 「〜の接続についてブリーフを生成して」。自分の独自の思考に基づいた
   構造化コンテンツブリーフが、SNS アプリを開く前に手に入る。

各ステップは対応する Skill（process-inbox / weekly-connections / generate-brief）で
実行される。→ [[concepts/skills]]

## デイリーノートと週次統合（ソース 3 より）

[[sources/personal-llm-harness-obsidian]] はデイリーノートの置き場を明確にする:
**常に `raw/daily/`**。意識の流れであり、エージェントが生成するものではないため
[[concepts/three-zone-architecture|生ソースゾーン]]に属する。ただしエージェントが
**定期的に統合する入力**になる。

毎週末、エージェントに 1 週間分のデイリーノートを読ませ、「繰り返すテーマ・保留中の決定・
wiki の概念候補・既存 ADR への接続」を抽出させる（**まだファイルを作らずレポートで提示**）。
これによりデイリーノートは「物を放り込む場所」から「wiki への構造化された週次入力源」に変わる。

## 要点

毎日「ゼロから始める」のをやめ、捕捉と整理を習慣化することで
[[concepts/compounding-knowledge|知識が複利で蓄積]]する。

## 関連

- [[synthesis]]
