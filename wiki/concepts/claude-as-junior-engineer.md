---
type: concept
tags: [claude-code, メンタルモデル, ワークフロー]
created: 2026-05-16
updated: 2026-05-16
sources: 1
---

# Claude を junior〜mid エンジニアと捉える

[[entities/claude-code]] を使ううえでの中心的なメンタルモデル。Claude Code を
「どんな難題でも 1 プロンプトで解く道具」と考えるのが最大の誤りとされる
[[sources/claude-code-best-practices]]。

## 要点

junior〜mid のエンジニアと同じく、Claude Code は:

- **定義の明確なタスク**を極めてうまく実行する。
- **コンテキストが曖昧・肥大している**と失敗する。

Claude は読心術を使えない。抽象的なタスクより、well-defined で routine なタスクに強い。

## 帰結

このモデルは他の推奨事項の根拠になっている。junior 開発者に良い仕事をさせる作法が、
そのまま Claude Code の作法になる:

- 仕事を小さく切る → [[concepts/atomic-tasks]]
  （「junior に 3 枚のチケットを渡して一度で綺麗な成果を期待する」のは無理）
- 先に計画させる → [[concepts/plan-mode]]
- 規約を明文化する → [[concepts/claude-md]]
- 成果を必ずレビューする → [[concepts/human-review]]

## 関連

- [[synthesis]]
