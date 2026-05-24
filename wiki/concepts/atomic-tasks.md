---
type: concept
tags: [claude-code, タスク分割, ワークフロー]
created: 2026-05-16
updated: 2026-05-16
sources: 1
---

# 仕事を atomic なタスクに分割する

[[entities/claude-code]] は複雑なタスクもこなせるが、**小さく区切る**ほうが
良い結果になり、反復回数も減る [[sources/claude-code-best-practices]]。

## 大きな課題を区切る

例: 「認証システム全体を作って」ではなく、

1. ログイン UI を作る
2. バリデーションを追加する
3. API に接続する
4. エラー状態を扱う

スコープを絞ったタスクのほうが Claude は明確に良いパフォーマンスを出す。

## 無関係なタスクを混ぜない

「2 つのバグを直し、UI を改善し、性能も最適化して」のような依頼は、
バグを部分的にしか直さず、UI 改善は無視され、雑な diff が出る——という結果になりがち。

junior 開発者に 3 枚のチケットを一度に渡し、一発で綺麗な成果を期待するのと同じ。
→ [[concepts/claude-as-junior-engineer]]

## 関連

- [[concepts/plan-mode]] — 計画段階でタスクを atomic に分解する
- [[synthesis]]
