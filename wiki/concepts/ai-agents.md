---
type: concept
tags: [claude-code, エージェント, 自動化]
created: 2026-05-16
updated: 2026-05-16
sources: 1
---

# AI エージェント — 自律的な自動化

[[entities/claude-code]] は [[concepts/skills|Skills]] よりさらに高度なツールとして
**AI エージェント**を提供する [[sources/claude-code-best-practices]]。

## Skills との違い

- エージェントは特定の問題を解くために実行する「プログラム」のようなもの
  （例: ユーザビリティテスト、コードレビュー、UI/UX 監査の支援）。
- Skills と違い、エージェントは**完全に自律的**になりうる。
- 例: デザインシステム監査エージェントは、特定条件（デザインシステムの変更など）で
  **自動的に起動**し、変更を検証してレポートを共有する。

## 位置づけ

繰り返すワークフロー → [[concepts/skills]]、条件付きで自律起動する自動化 → エージェント、
という階層になる。活動の自動化を進める手段。

## 関連

- [[synthesis]]
