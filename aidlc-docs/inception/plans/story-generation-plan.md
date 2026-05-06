# Story Generation Plan — ダメ人間ランキング

## Context
- **要件ドキュメント**: `aidlc-docs/inception/requirements/requirements.md`
- **Vision**: `inputs/vision.md`（3ペルソナ定義済み）
- **Tech Env**: `inputs/tech-env.md`

---

## Part 1: Planning Questions

以下の質問に回答してください。各 `[Answer]:` タグの後に選択肢の文字を記入してください。

---

### Question 1
ユーザーストーリーの構成アプローチをどれにしますか？

A) 機能ベース（Feature-Based）— 認証・入力・スコア計算・ランキング・共有の機能単位でストーリーを構成
B) ペルソナベース（Persona-Based）— 3ペルソナ（自己管理が苦手な社会人・比較したい人・自虐好き）ごとにストーリーを構成
C) エピックベース（Epic-Based）— 大きなエピックの下にサブストーリーを階層構成（例: 「ダメ記録エピック」の下に入力・保存・スコア計算）
D) ハイブリッド（機能ベース + ペルソナへのマッピング）— 機能単位でストーリーを作成し、各ペルソナへのマッピングを付記
X) Other (please describe after [Answer]: tag below)

[Answer]: B

---

### Question 2
受け入れ基準（Acceptance Criteria）の詳細度はどのレベルにしますか？

A) 高レベル（1〜2条件のみ）— 「〜できること」レベルの簡潔な条件
B) 標準（3〜5条件）— Given/When/Then 形式で主要シナリオと境界ケースをカバー
C) 詳細（5条件以上）— エッジケース・エラーケース・性能条件も含む包括的な条件
X) Other (please describe after [Answer]: tag below)

[Answer]: B

---

### Question 3
ストーリーの粒度（サイズ）はどの程度にしますか？

A) 大粒度（エピック相当）— 1画面・1機能単位で1ストーリー（例:「ダメ要素入力画面を使う」）
B) 中粒度（スプリント1〜2日）— 1操作フロー単位（例:「ダメ要素を入力してスコアを確認する」）
C) 細粒度（スプリント数時間〜1日）— 1アクション単位（例:「スマホ依存度の時間数を入力する」）
X) Other (please describe after [Answer]: tag below)

[Answer]: B

---

## Part 2: Generation Plan

（ユーザーの回答後に実行）

### Step 1: ペルソナ定義
- [x] `aidlc-docs/inception/user-stories/personas.md` を作成
- [x] vision.md の3ペルソナを詳細化（名前・年齢・背景・目標・ペインポイント・ダメ傾向）
- [x] 各ペルソナのプライマリユースケースを定義

### Step 2: ユーザーストーリー生成
- [x] `aidlc-docs/inception/user-stories/stories.md` を作成
- [x] 回答された構成アプローチ（Q1: ペルソナベース）に従ってストーリーを作成
- [x] INVEST 基準（Independent, Negotiable, Valuable, Estimable, Small, Testable）を適用
- [x] 回答された詳細度（Q2: 標準 Given/When/Then）で受け入れ基準を記述
- [x] 回答された粒度（Q3: 中粒度）でストーリーサイズを調整

### Step 3: カバレッジ確認
- [x] FR-01〜FR-06 の全機能要件がいずれかのストーリーにカバーされていることを確認
- [x] 3ペルソナ全員に関連するストーリーが存在することを確認
- [x] スコア計算・偏差値・継続性ボーナスの受け入れ基準が明確であることを確認

### Step 4: トレーサビリティマトリクス作成
- [x] ストーリー ↔ 要件（FR番号）の対応表を stories.md に付記
- [x] ストーリー ↔ ペルソナの対応表を付記
