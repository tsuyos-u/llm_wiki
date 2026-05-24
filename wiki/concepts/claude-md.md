---
type: concept
tags: [claude-code, claude-md, 設定]
created: 2026-05-16
updated: 2026-05-16
sources: 4
---

# CLAUDE.md — コントロールレイヤー

`CLAUDE.md` はプロジェクト固有の指示を [[entities/claude-code]] に与える設定ファイル。
ソースは「最も使われていないレバーの 1 つ」と指摘する [[sources/claude-code-best-practices]]。

## 何を書くか

- デザインシステムの規則（デザインシステムを使うなら専用セクションを設ける）
- コード規約（例: TypeScript のみ、関数コンポーネント、インラインスタイル禁止）
- do / don't パターン
- 主要ファイルへの参照

例（ソースより）:

```
## Design System Rules
- Use spacing tokens from theme.ts
- Do NOT hardcode colors
- Use Button from /components/ui/button

## Code Standards
- TypeScript only
- Functional components
- No inline styles
```

## クリーンに保つ

CLAUDE.md 自体もコンテキストを消費する。指示を本体に詰め込まず、**参照ファイルを指す**
書き方にする（例: `For call to action buttons rules check @components/Button.md`）。
これは [[concepts/context-management]] の一部でもある [[sources/claude-code-best-practices]]。

## 永続システムプロンプトとして

Claude Code はディレクトリ内で起動すると `CLAUDE.md` を探す。これは**永続的な
システムプロンプト**として働き、ユーザーが誰か・領域がどう構造化されているか・
守るべき厳格なルールをエージェントに伝える。「無ければ Claude は盲目、有れば
JARVIS になる」[[sources/jarvis-obsidian-claude-code]]。

[[sources/jarvis-obsidian-claude-code]] の CLAUDE.md は次の節を持つ:

- **Identity** — 自分が誰で、何をし、読者は誰か。
- **Vault Structure** — フォルダ構成の説明（→ [[concepts/organize-by-type]]）。
- **Voice & Hard Rules** — 文体と禁止事項（例: `.env` を読まない、`04-PUBLISHED` を
  明示指示なく変更しない、決められた構造の外にフォルダを作らない）。
- **Primary Jobs** — エージェントの主要な仕事の列挙。

本 Wiki の `CLAUDE.md` も同じ役割（スキーマ＝規約・ワークフロー定義）を担う。

## Zone 0 — スキーマ層として

[[sources/personal-llm-harness-obsidian]] は `CLAUDE.md` を、コンテンツではなく
**運用ルールの層（Zone 0）**と位置づける。毎セッション読み込まれ、誰がどのゾーンに
書けるか・wikilink 規約・取り込み規則を定義する。→ [[concepts/three-zone-architecture]]

このソースの `CLAUDE.md` は「**厳格な制限**」節を持つ: 確認なしに削除しない／`git push`
しない／`CLAUDE.md` 自身を編集しない／5 ファイル超に影響するなら計画を見せる、など。
これは [[concepts/agent-security]] の防御層の 1 つでもある。本 Wiki の `CLAUDE.md` も
同じくスキーマ層として機能する。

実装によってはこのスキーマ層を `SCHEMA.md` と呼ぶ。スキーマは LLM の**コンパイラ設定**で、
ページ構造・テンプレート・frontmatter・引用形式・矛盾処理・禁止事項を定義する
[[sources/should-you-try-karpathy-llm-wiki]]。スキーマが無ければ LLM は毎回「自由演技」し、
wiki はすぐ不整合な寄せ集めに崩れる——wiki 品質への最大のレバーとされる。

## 関連

- [[concepts/claude-as-junior-engineer]] — 規約の明文化は junior に規約を渡すのと同じ
- [[concepts/second-brain]] — CLAUDE.md はセカンドブレイン成立の前提条件の 1 つ
- [[concepts/three-zone-architecture]] — CLAUDE.md は Zone 0
- [[synthesis]]
