---
type: source
tags: [llm-wiki, zettelkasten, rag, ナレッジマネジメント, エッセイ]
created: 2026-05-16
updated: 2026-05-16
sources: 1
---

# Karpathy の LLM Wiki は本当に試す価値があるか（ソース要約）

## 出典

- 元ファイル: `raw/Should You Actually Try Karpathy's LLM Wiki?.md`
- 原題: "Should You Actually Try Karpathy's LLM Wiki?"
- 著者: 王樹義（wshuyi、`@wshuyi`、`wshuyi.medium.com`）
- 形式: 読者「Deng Yue」の 2 つの質問に答える考察エッセイ
- 取得日: 2026-05-16
- 注: 公開日は本文に明記なし。内容（[[entities/andrej-karpathy|Karpathy]] の gist は
  2026-04-04 公開、著者の wiki は 4/8 初期化・4/11 時点で 84 ページ）から 2026 年 4 月頃。

## 概要

[[concepts/llm-wiki-pattern|Karpathy の LLM Wiki]]を「試す価値はあるか」を、知識整理と
AI 実装の観点から論じる。結論は **「ある。ただし『自動で考えてくれる機械』ではなく、
境界の明確な知識コンパイルのワークフロー』として扱う場合に限る」**。
著者は [[entities/hermes|Hermes]] の `llm-wiki` ワークフローで実際に 84 ページの wiki を運用している。

## RAG との本質的違い

[[concepts/knowledge-compilation-vs-rag]] を参照。素朴な RAG は毎クエリでゼロから断片を
再発見し蓄積がない。LLM Wiki は作業を「書き込み時」に移し、新ソース取り込みのたびに
十数ページを更新して知識を編み込む。RAG = 毎回冷蔵庫から生の食材を出して一から調理、
LLM Wiki = 下味・出汁・薬味が仕込み済みで調理時は組み立てるだけ。

## 70 年前のいとこ — Zettelkasten

[[concepts/zettelkasten]] を参照。Luhmann の Zettelkasten と LLM Wiki は精神的に「いとこ」。
4 点で一致する: ①クエリ時のその場合成を拒否し蓄積を優先 ②コンパイル優先 ③階層を拒否し
番号とリンクのネットワーク ④システムを「対話相手」とみなす。LLM Wiki は Luhmann の方法の
「時間を食う非思考部分」を肩代わりする。

## 中核の主張 — 記帳コスト

[[concepts/bookkeeping-cost]] を参照。知識ベース維持の grunt work は読書や思考ではなく
**記帳（分類・採番・相互参照更新・索引構築）**。過去 wiki が失敗したのは、この機械的コストが
成長とともに制御不能に膨らむから。LLM がそれを潰したことで、wiki という形式が再び成立した。

## 解決される 4 つの痛点

1. **作っても使わない** — 知識資産が、維持・整理の負担で「負債」化する。
2. **散らばった真珠** — 手作業の索引が維持できず、記事がネットワークでなくバラバラに。
3. **ノート PC を閉じた瞬間、何も思い出せない** — 多すぎる蓄積を手で辿れない。
4. **コンテキストドリフト** — 古い記事の結論が更新されず「現在の見解」が静かに陳腐化する。
   Karpathy の lint が「古い主張」を健康チェック項目に挙げる。週 1 回の lint 推奨。

## 重要な但し書き — raw 層は「自分の声」で

[[concepts/raw-layer-curation]] を参照。このパラダイムが効くかは **raw 層の中身次第**。
クリップ記事や他人の PDF を全部放り込むと、compiled wiki は「他人の見解の構造化された集約」
になり**自分の声でない**。著者は意図的に、自分が消化したもの（自著 234 記事＋個人ノート
1,789 件）だけを raw に置く——wiki を「自分の思考の地図」にするため。

## 5 ステップのワークフロー

①3 層ディレクトリ骨格を作る（`raw/`＋ wiki 層＋`SCHEMA.md`）→ ②`SCHEMA.md` を生成
（LLM のコンパイラ設定。最重要かつ見落としやすい）→ ③新ソースを取り込み複数ページを同期更新
→ ④クエリし、良い回答を `queries/` に書き戻す（複利効果）→ ⑤lint で定期健康チェック。
本 Wiki の `/ingest`・`/query`・`/lint` に対応する。

## 3 つの落とし穴

1. **いきなりベクトル DB に手を出さない** — 84 ページの wiki でベクトル DB は不要。
   中規模なら `index.md` の一行要約ナビで十分。ベクトル DB は最適化であって出発点ではない。
2. **主資産は Markdown ＋ Git に保つ** — ツールは破綻・仕様変更・エクスポート封鎖しうる。
   どのエディタでも開け、どの AI でも読み書きでき、git で誤りを巻き戻せる。
3. **幻覚はスキーマ層で止める** — LLM は幻覚を wiki に**書き込み**、それが「歴史」となって
   下流のクエリに引用され汚染が広がる。`sources:` 必須・raw 不変・`index`/`log` 監査証跡を
   スキーマに最初から組み込む。→ [[concepts/agent-security]]

## 信号機の原則

[[concepts/traffic-light-principle]] を参照。緑（要約・索引・リンク補完など完全外注可）／
黄（矛盾裁定・概念統合・廃止判断は人間と協働）／赤（中核事実・価値判断・最終サインオフは
外注厳禁）。「認知のハンドシェイク」——人は写字生からレビュアーに昇格するが、完全には手を引けない。

## 関連

- このソースが大きく補強するテーゼ: [[synthesis]]
- 系譜: [[concepts/zettelkasten]]（Luhmann）、Vannevar Bush の Memex（1945）。
- 観察: 著者は raw にクリップ記事を入れない。本 Wiki は逆にサードパーティ記事を raw に
  置いており、このソースの基準では「自分の声」の欠如が論点になる。→ [[concepts/raw-layer-curation]]
