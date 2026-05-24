---
type: concept
tags: [claude-code, レビュー, リスク管理]
created: 2026-05-16
updated: 2026-05-16
sources: 3
---

# 人間によるレビュー — 検証者であり続ける

[[entities/claude-code]] は速く動くが、常に正しいわけではない。「AI のすることを
すべて信じる」罠に陥ると、本番データの消去のような重大な問題に直面しうる
[[sources/claude-code-best-practices]]。

## 基本原則

> Claude = 生成者（generator）、あなた = 検証者（validator）

AI が誤る可能性を完全には排除できないが、リスクは最小化できる。

## リスクを下げる方法

- 実装前にロジックを計画する → [[concepts/plan-mode]]
- エラー処理とエッジケースを明示的に依頼する
- 定期的にコード監査を実行する

## 計画ゲート — 書き込み前に承認する

[[sources/personal-llm-harness-obsidian]] は、検証を「事後レビュー」だけでなく
**事前のゲート**として組み込む。`/wiki-ingest` は wiki/ に 1 行も書く前に取り込み計画を
提示し、人間の承認を待つ。「実行前に計画を提示する」ことこそ「有用なエージェント」と
「人を轢くエージェント」を分ける、とする。これは仕組み化された
[[concepts/agent-security]]（`allowed-tools`・git・厳格な制限）の一部でもある。

## 位置づけ

人間の役割は「キュレーション・方向づけ・検証」。これは
[[concepts/claude-as-junior-engineer]] というメンタルモデルの当然の帰結であり、
[[synthesis]] の中核となる主張。

どの作業を LLM に外注し、どれを人間が握るかをゾーンで具体化したのが
[[concepts/traffic-light-principle|信号機の原則]]（緑＝完全外注可／黄＝協働／赤＝外注厳禁）
[[sources/should-you-try-karpathy-llm-wiki]]。「人は写字生からレビュアーへ昇格するが、
完全には手を引けない」。

## 関連

- [[concepts/traffic-light-principle]] — 外注の可否をゾーンで分ける
- [[synthesis]]
