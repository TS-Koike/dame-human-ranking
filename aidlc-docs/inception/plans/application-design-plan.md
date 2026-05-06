# Application Design Plan — ダメ人間ランキング

## Context
- **要件**: `aidlc-docs/inception/requirements/requirements.md`
- **ストーリー**: `aidlc-docs/inception/user-stories/stories.md`

---

## Part 1: 設計判断の確認質問

以下の質問に回答してください。各 `[Answer]:` タグの後に選択肢の文字を記入してください。

---

### Question 1
Strands Agents の活用スコープをどうしますか？（FR-04-5: 「スコア計算とラベル生成を統合したエージェントフロー」）

A) ラベル生成のみ — Strands Agents は Bedrock へのプロンプト送信・ラベル取得のみを担当。スコア計算は Python 関数として独立実装
B) スコア計算 + ラベル生成の統合フロー — Strands Agents のツール呼び出しでスコア計算とラベル生成を1エージェントフローとして実装（tool: calculate_score → tool: generate_label）
C) 入力〜スコア〜ラベルの全フロー — ユーザー入力受け取りからスコア計算・保存・ラベル生成まで Strands Agents が一括オーケストレーション
X) Other (please describe after [Answer]: tag below)

[Answer]: B

---

### Question 2
ソシャゲ課金額の偏差値計算（全ユーザーの累計SUM分布）をどのタイミングで実行しますか？

A) リアルタイム — ランキング取得 API が呼ばれるたびに全ユーザーの累計SUM を集計して偏差値を計算（シンプルだがユーザー増加でレイテンシが増える）
B) 入力時更新 — ユーザーが入力・保存したタイミングで自分の偏差値スコアを計算し DynamoDB に保存（ランキング取得は保存済みスコアを参照するだけ）
C) スケジュールバッチ — Lambda を定期実行（例: 1時間おき）して全ユーザーの偏差値を再計算・DynamoDB を更新
X) Other (please describe after [Answer]: tag below)

[Answer]: A

---

### Question 3
Next.js フロントエンドのデータフェッチング・状態管理をどうしますか？

A) TanStack Query (React Query) — サーバー状態管理に特化。キャッシュ・再フェッチ・ローディング状態を自動管理
B) SWR — シンプルなデータフェッチング。Next.js との親和性が高い
C) 標準の fetch + useState/useEffect のみ — 外部ライブラリなし。シンプルに実装
X) Other (please describe after [Answer]: tag below)

[Answer]: A

---

## Part 2: 設計生成計画

（ユーザーの回答後に実行）

### Step 1: コンポーネント定義
- [x] `aidlc-docs/inception/application-design/components.md` を作成
- [x] 全コンポーネント（バックエンド・フロントエンド）を定義
- [x] 各コンポーネントの責務・インターフェースを記述

### Step 2: コンポーネントメソッド定義
- [x] `aidlc-docs/inception/application-design/component-methods.md` を作成
- [x] 各コンポーネントのメソッドシグネチャを定義
- [x] 入出力型・高レベルの目的を記述

### Step 3: サービスレイヤー定義
- [x] `aidlc-docs/inception/application-design/services.md` を作成
- [x] サービス定義・責務・オーケストレーションパターンを記述

### Step 4: 依存関係・データフロー定義
- [x] `aidlc-docs/inception/application-design/component-dependency.md` を作成
- [x] 依存関係マトリクス・コミュニケーションパターン・データフローを記述

### Step 5: 統合設計書作成
- [x] `aidlc-docs/inception/application-design/application-design.md` を作成（上記4ファイルの統合）
