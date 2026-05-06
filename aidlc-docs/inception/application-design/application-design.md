# Application Design — ダメ人間ランキング（統合設計書）

## 設計概要

| 項目 | 内容 |
|---|---|
| アーキテクチャスタイル | REST API + Serverless（Lambda + API Gateway） |
| バックエンド | FastAPI (Python 3.12) on AWS Lambda（Mangum adapter） |
| フロントエンド | Next.js (TypeScript) + TanStack Query |
| 認証 | Amazon Cognito User Pool（メール + パスワード） |
| データストア | Amazon DynamoDB（EntryTable） |
| LLM | Amazon Bedrock Claude Haiku 4.5（ap-northeast-1） |
| エージェント | Strands Agents（スコア計算 + ラベル生成統合フロー） |

---

## コンポーネント一覧

| ID | 名前 | 種別 | 場所 |
|---|---|---|---|
| BC-01 | AuthMiddleware | Backend | `backend/api/middleware/auth.py` |
| BC-02 | EntryRouter | Backend | `backend/api/routers/entry.py` |
| BC-03 | RankingRouter | Backend | `backend/api/routers/ranking.py` |
| BC-04 | ScoringAgent | Backend | `backend/scoring/agent.py` |
| BC-05 | ScoreCalculator | Backend | `backend/scoring/calculator.py` |
| BC-06 | EntryRepository | Backend | `backend/scoring/repository.py` |
| BC-07 | RankingService | Backend | `backend/ranking/service.py` |
| SV-01 | ScoringService | Service | `backend/scoring/service.py` |
| SV-02 | RankingService | Service | `backend/ranking/service.py` |
| FC-01 | AuthProvider | Frontend | `frontend/src/providers/AuthProvider.tsx` |
| FC-02 | EntryForm | Frontend | `frontend/src/components/EntryForm.tsx` |
| FC-03 | ScoreResultView | Frontend | `frontend/src/components/ScoreResultView.tsx` |
| FC-04 | RankingView | Frontend | `frontend/src/components/RankingView.tsx` |
| FC-05 | ShareButton | Frontend | `frontend/src/components/ShareButton.tsx` |
| FC-06 | APIClient | Frontend | `frontend/src/lib/apiClient.ts` |

---

## REST API エンドポイント

| メソッド | パス | 認証 | 説明 |
|---|---|---|---|
| POST | `/entries` | JWT必須 | ダメ要素入力・スコア計算・保存 |
| GET | `/entries/today` | JWT必須 | 当日入力済みエントリー取得 |
| GET | `/rankings` | JWT必須 | ランキング取得（category・period クエリパラメータ） |

---

## 主要設計判断

| # | 判断 | 決定内容 | 根拠 |
|---|---|---|---|
| 1 | Strands Agents スコープ | スコア計算 + ラベル生成の統合フロー（tool: calculate_score → generate_label） | FR-04-5「スコア計算とラベル生成を統合」、ユーザー選択 Q1-B |
| 2 | 偏差値計算タイミング | リアルタイム（ランキング取得時に全ユーザーの累計SUM を集計） | ユーザー選択 Q2-A |
| 3 | フロントエンド状態管理 | TanStack Query（React Query） | ユーザー選択 Q3-A |
| 4 | DynamoDB ソシャゲデータ | 生の課金額（円）を保存。偏差値スコアはランキング時に都度計算 | Q2-A の結果・再計算を可能にする |
| 5 | Lambda 構成 | 単一 Lambda（FastAPI + Mangum）で全 API を処理 | tech-env.md の指定・シンプルな構成 |
| 6 | 認証フロー | Cognito JWT をフロントエンドが保持し、APIClient が全リクエストに付与 | FR-01, NFR-03-4 |

---

## 詳細設計書

各詳細設計は以下のファイルを参照：

- **コンポーネント定義**: `components.md`
- **メソッドシグネチャ**: `component-methods.md`
- **サービスオーケストレーション**: `services.md`
- **依存関係・データフロー**: `component-dependency.md`

---

## プロジェクト構成（ファイルツリー概要）

```
dame-human-ranking/
├── backend/
│   ├── api/
│   │   ├── middleware/
│   │   │   └── auth.py              # BC-01: AuthMiddleware
│   │   ├── routers/
│   │   │   ├── entry.py             # BC-02: EntryRouter
│   │   │   └── ranking.py           # BC-03: RankingRouter
│   │   ├── models/                  # Pydantic モデル
│   │   └── main.py                  # FastAPI app + Mangum handler
│   ├── scoring/
│   │   ├── agent.py                 # BC-04: ScoringAgent (Strands)
│   │   ├── calculator.py            # BC-05: ScoreCalculator
│   │   ├── repository.py            # BC-06: EntryRepository
│   │   └── service.py               # SV-01: ScoringService
│   ├── ranking/
│   │   └── service.py               # SV-02 / BC-07: RankingService
│   ├── pyproject.toml               # uv 管理
│   └── tests/
│       ├── unit/
│       │   ├── test_calculator.py
│       │   └── test_ranking_service.py
│       └── integration/
│           └── test_entry_api.py
└── frontend/
    ├── src/
    │   ├── providers/
    │   │   └── AuthProvider.tsx     # FC-01
    │   ├── components/
    │   │   ├── EntryForm.tsx        # FC-02
    │   │   ├── ScoreResultView.tsx  # FC-03
    │   │   ├── RankingView.tsx      # FC-04
    │   │   └── ShareButton.tsx      # FC-05
    │   ├── lib/
    │   │   └── apiClient.ts         # FC-06
    │   ├── hooks/                   # TanStack Query hooks
    │   │   ├── useCreateEntry.ts
    │   │   └── useRanking.ts
    │   └── app/                     # Next.js App Router
    │       ├── page.tsx             # ホーム（EntryForm）
    │       ├── result/page.tsx      # スコア結果
    │       └── ranking/page.tsx     # ランキング
    ├── package.json
    └── tsconfig.json
```
