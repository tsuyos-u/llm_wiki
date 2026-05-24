---
type: source
tags: [claude-code, ベストプラクティス, ワークフロー]
created: 2026-05-16
updated: 2026-05-16
sources: 1
---

# Claude Code ベストプラクティス（ソース要約）

## 出典

- 元ファイル: `raw/Claude Code Best Practices.md`
- 原題: "8 practical recommendations for making the most of Claude Code"
- 媒体: uxplanet.org（Medium）掲載の記事。記事内リンクから、著者は
  Claude Code の有料ガイドを `babich.gumroad.com` で販売する人物（Nick Babich と推測）。
- 取得日: 2026-05-16
- 注: 元ファイルに著者名・公開日のメタデータは含まれていない（本文のみ）。

## 概要

Claude Code を使いこなすための **7 つの推奨事項＋ボーナス 1** をまとめた実践記事。
一貫する主張は「Claude は強力だが万能ではなく、**well-defined で routine なタスク**に
強い。成果は人間側の規律（計画・コンテキスト管理・タスク分割・レビュー）で決まる」。

## 8 つの推奨事項

1. **junior〜mid エンジニアとして扱う** — 1 プロンプトで難題を解く道具ではない。
   定義の明確なタスクは極めて得意だが、曖昧・肥大したコンテキストでは失敗する。
   → [[concepts/claude-as-junior-engineer]]
2. **CLAUDE.md をコントロールレイヤーに** — デザインシステム規則・コード規約・
   do/don't・主要ファイル参照を書く。最も使われていないレバーの 1 つ。
   → [[concepts/claude-md]]
3. **複雑なタスクは Plan Mode から** — いきなり実装せず計画に投資する。
   「計画依頼 → レビュー・改善 → 承認 → 実行」。超複雑な機能には Ultraplan。
   → [[concepts/plan-mode]]
4. **コンテキストを厳しく管理** — `性能 = コンテキストの質 / コンテキストの量`。
   リポジトリ全体の投入を避け、CLAUDE.md は参照中心に保ち、`/compact`・`/clear` を使う。
   → [[concepts/context-management]]
5. **atomic なタスクに分割** — 大きな課題は小さく区切ると良い結果になる。
   無関係な複数タスクを 1 回に混ぜない。
   → [[concepts/atomic-tasks]]
6. **繰り返すワークフローに Skills** — 再利用可能な AI プレイブック。
   「1 スキル＝1 ジョブ」「入出力を明確に」。
   → [[concepts/skills]]
7. **AI エージェントで自動化** — Skills より高度。条件で自律的に起動できる。
   → [[concepts/ai-agents]]
8. **（ボーナス）すべてをレビュー** — `Claude = 生成者、あなた = 検証者`。
   計画・エラー処理/エッジケースの依頼・定期的なコード監査でリスクを最小化する。
   → [[concepts/human-review]]

## 関連

- 対象プロダクト: [[entities/claude-code]]
- このソースが寄与するテーゼ: [[synthesis]]
