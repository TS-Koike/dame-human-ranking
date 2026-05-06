# Unit of Work Plan — ダメ人間ランキング

## Context
- **Application Design**: `aidlc-docs/inception/application-design/application-design.md`
- **コンポーネント**: BC-01〜BC-07, SV-01〜SV-02, FC-01〜FC-06
- **ストーリー**: US-0-1, US-1-1〜1-3, US-2-1〜2-3, US-3-1〜3-2

---

## Part 1: 分割判断の確認質問

以下の質問に回答してください。各 `[Answer]:` タグの後に選択肢の文字を記入してください。

---

### Question 1
ユニット（作業単位）の分割粒度をどうしますか？

A) 2ユニット — バックエンド全体（api/ + scoring/ + ranking/）+ フロントエンド
B) 3ユニット — バックエンドCore（認証・入力・スコアリング）+ バックエンドRanking（ランキング・偏差値） + フロントエンド
C) 4ユニット — バックエンドCore（認証・入力・スコアリング）+ バックエンドRanking + フロントエンドEntryUI（入力・結果） + フロントエンドRankingUI（ランキング・シェア）
X) Other (please describe after [Answer]: tag below)

[Answer]: B

---

### Question 2
ユニットの実装順序はどうしますか？

A) バックエンド優先 — バックエンドを先に完成させてからフロントエンドを実装（APIコントラクト確定後にUI開発）
B) 並行開発 — バックエンドとフロントエンドを同時進行（モックAPIで先行UI開発）
C) 縦断開発（ストーリーベース） — 1ストーリーごとにバックエンド→フロントエンドを完成させる
X) Other (please describe after [Answer]: tag below)

[Answer]: B

---

### Question 3
`EntryRepository`（DynamoDB アクセス層）は ScoringService と RankingService の両方が使います。どのユニットに配置しますか？

A) バックエンドCore ユニットに配置（ScoringServiceと同居）し、RankingユニットはCoreユニットのコードを参照
B) 独立したSharedライブラリとして `backend/shared/` に配置し、両ユニットからインポート
C) 各ユニットにコピー（ScoringRepository と RankingRepository として分離定義）
X) Other (please describe after [Answer]: tag below)

[Answer]: B

---

## Part 2: ユニット生成計画

（ユーザーの回答後に実行）

### Step 1: ユニット定義
- [x] `aidlc-docs/inception/application-design/unit-of-work.md` を作成
- [x] 各ユニットの名前・責務・含まれるコンポーネントを定義
- [x] コード組織戦略（ディレクトリ構成）を記載

### Step 2: 依存関係マトリクス
- [x] `aidlc-docs/inception/application-design/unit-of-work-dependency.md` を作成
- [x] ユニット間の依存関係・実装順序を定義

### Step 3: ストーリーマッピング
- [x] `aidlc-docs/inception/application-design/unit-of-work-story-map.md` を作成
- [x] 全9ストーリー（US-0-1 〜 US-3-2）をユニットにマッピング
- [x] カバレッジ確認（全ストーリーがいずれかのユニットに割り当てられていること）
