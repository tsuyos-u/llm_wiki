---
type: concept
tags: [claude-code, plan-mode, ワークフロー]
created: 2026-05-16
updated: 2026-05-16
sources: 1
---

# Plan Mode — 計画してから実装する

[[entities/claude-code]] が持つ、実装前に計画を立てる専用モード。いきなり実装
（プロトタイプ作成・コード記述）に飛びつかず、計画に投資することが推奨される
[[sources/claude-code-best-practices]]。

## 使うべき場面

- 機能開発
- リファクタリング
- 複数ステップのフロー

## ワークフロー

1. 計画を依頼する
2. 計画をレビュー・改善する
3. 承認する
4. 実行する

これにより Claude が拙速に悪いコードへ突き進むのを防ぎ、構造的な思考を強制できる。

## Ultraplan

非常に複雑な機能では **Ultraplan**（強化版 Plan Mode）を使い、計画能力を最大化する
[[sources/claude-code-best-practices]]。

## 関連

- [[concepts/atomic-tasks]] — 計画の中で課題を小さく区切る
- [[concepts/human-review]] — 計画レビューは「検証者としての人間」の最初の関門
- [[synthesis]]
