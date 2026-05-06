# Unit of Work — ダメ人間ランキング

## 分割方針
- **3ユニット**: Backend-Core / Backend-Ranking / Frontend
- **開発モデル**: 並行開発（Frontend はモック API で先行開発、バックエンド完成後に統合）
- **共有コード**: `backend/shared/` に EntryRepository を配置し両バックエンドユニットが参照

---

## Unit 1: Backend-Core（認証・入力・スコアリング）

| 項目 | 内容 |
|---|---|
| ユニット名 | backend-core |
| 種別 | Module（同一 Lambda デプロイ） |
| 優先度 | 高（Frontend との統合テストに必要） |

### 責務
- Amazon Cognito JWT の検証・ユーザーコンテキスト抽出
- ダメ要素入力の受け付け・バリデーション
- Strands Agents によるスコア計算 + ダメラベル生成
- エントリーの DynamoDB 保存

### 含まれるコンポーネント
| コンポーネント | ファイル |
|---|---|
| BC-01: AuthMiddleware | `backend/api/middleware/auth.py` |
| BC-02: EntryRouter | `backend/api/routers/entry.py` |
| BC-04: ScoringAgent | `backend/scoring/agent.py` |
| BC-05: ScoreCalculator | `backend/scoring/calculator.py` |
| SV-01: ScoringService | `backend/scoring/service.py` |
| Pydanticモデル | `backend/api/models/` |
| FastAPI メイン | `backend/api/main.py` |

### 依存する共有コード
- `backend/shared/repository.py` (EntryRepository)
- `backend/shared/models.py` (Entry, CategoryScores など共有データモデル)

### ディレクトリ構成
```
backend/
├── api/
│   ├── middleware/
│   │   └── auth.py
│   ├── routers/
│   │   └── entry.py
│   ├── models/
│   │   └── entry.py
│   └── main.py
├── scoring/
│   ├── agent.py
│   ├── calculator.py
│   └── service.py
├── shared/               ← Unit 1 のセットアップで作成（Unit 2 も参照）
│   ├── repository.py
│   └── models.py
└── tests/
    └── unit/
        ├── test_calculator.py
        └── test_scoring_agent.py
```

### 主要 API エンドポイント
| メソッド | パス | 説明 |
|---|---|---|
| POST | `/entries` | ダメ要素入力・スコア計算・保存 |
| GET | `/entries/today` | 当日入力済みエントリー取得 |

---

## Unit 2: Backend-Ranking（ランキング・偏差値）

| 項目 | 内容 |
|---|---|
| ユニット名 | backend-ranking |
| 種別 | Module（同一 Lambda デプロイ） |
| 優先度 | 高（Unit 1 の shared/ セットアップ後に開始可能） |

### 責務
- カテゴリ別・期間別ランキングの集計
- ソシャゲ課金額のリアルタイム偏差値計算
- ランキング結果の返却（自分のエントリー強調フラグ付き）

### 含まれるコンポーネント
| コンポーネント | ファイル |
|---|---|
| BC-03: RankingRouter | `backend/api/routers/ranking.py` |
| BC-07/SV-02: RankingService | `backend/ranking/service.py` |

### 依存する共有コード
- `backend/shared/repository.py` (EntryRepository)
- `backend/shared/models.py`

### ディレクトリ構成
```
backend/
├── api/
│   └── routers/
│       └── ranking.py
├── ranking/
│   └── service.py
└── tests/
    ├── unit/
    │   └── test_ranking_service.py
    └── integration/
        └── test_ranking_api.py
```

### 主要 API エンドポイント
| メソッド | パス | 説明 |
|---|---|---|
| GET | `/rankings` | ランキング取得（category・period クエリパラメータ） |

---

## Unit 3: Frontend（UI 全体）

| 項目 | 内容 |
|---|---|
| ユニット名 | frontend |
| 種別 | Module（Next.js / Vercel or S3 + CloudFront） |
| 優先度 | 高（並行開発・モック API で先行） |

### 責務
- Cognito 認証 UI（サインイン・サインアップ）
- ダメ要素入力フォームとスコア結果表示
- カテゴリ別タブ・期間フィルター付きランキング表示
- X（旧Twitter）テキストシェア

### 含まれるコンポーネント
| コンポーネント | ファイル |
|---|---|
| FC-01: AuthProvider | `frontend/src/providers/AuthProvider.tsx` |
| FC-02: EntryForm | `frontend/src/components/EntryForm.tsx` |
| FC-03: ScoreResultView | `frontend/src/components/ScoreResultView.tsx` |
| FC-04: RankingView | `frontend/src/components/RankingView.tsx` |
| FC-05: ShareButton | `frontend/src/components/ShareButton.tsx` |
| FC-06: APIClient | `frontend/src/lib/apiClient.ts` |
| TanStack Query hooks | `frontend/src/hooks/` |
| Next.js pages | `frontend/src/app/` |

### 並行開発のモック戦略
- `frontend/src/lib/mockApiClient.ts` を作成し、バックエンド完成前はモックレスポンスを返す
- 環境変数 `NEXT_PUBLIC_USE_MOCK=true` でモック/本物を切り替え
- バックエンド統合時は `apiClient.ts` に差し替えるだけで完了

### ディレクトリ構成
```
frontend/
├── src/
│   ├── providers/
│   │   └── AuthProvider.tsx
│   ├── components/
│   │   ├── EntryForm.tsx
│   │   ├── ScoreResultView.tsx
│   │   ├── RankingView.tsx
│   │   └── ShareButton.tsx
│   ├── lib/
│   │   ├── apiClient.ts
│   │   └── mockApiClient.ts    ← 並行開発用モック
│   ├── hooks/
│   │   ├── useCreateEntry.ts
│   │   └── useRanking.ts
│   └── app/
│       ├── page.tsx            ← ホーム（EntryForm）
│       ├── result/
│       │   └── page.tsx        ← スコア結果 + ShareButton
│       ├── ranking/
│       │   └── page.tsx        ← ランキング
│       ├── auth/
│       │   ├── signin/page.tsx
│       │   └── signup/page.tsx
│       └── layout.tsx
├── package.json
└── tsconfig.json
```

---

## 共有コード: backend/shared/

| ファイル | 内容 |
|---|---|
| `backend/shared/repository.py` | EntryRepository (DynamoDB アクセス層) |
| `backend/shared/models.py` | Entry, CategoryScores, ScoredEntry など共有データモデル |

> **注意**: `backend/shared/` は Unit 1 のセットアップ時に作成する。  
> Unit 2 のランキング開発前に EntryRepository のインターフェースを確定しておくこと。
