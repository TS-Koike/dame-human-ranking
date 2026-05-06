# Component Dependency — ダメ人間ランキング

## 依存関係マトリクス

| コンポーネント | 依存先 |
|---|---|
| EntryRouter | AuthMiddleware, ScoringService |
| RankingRouter | AuthMiddleware, RankingService |
| ScoringService | ScoringAgent, EntryRepository |
| ScoringAgent | ScoreCalculator（tool）, Bedrock（外部）|
| ScoreCalculator | なし（純粋関数） |
| RankingService | EntryRepository |
| EntryRepository | DynamoDB（外部） |
| AuthMiddleware | Cognito JWKS（外部） |
| FC: EntryForm | APIClient（useCreateEntry） |
| FC: RankingView | APIClient（useRanking） |
| FC: ScoreResultView | ShareButton |
| FC: ShareButton | なし（window.open） |
| FC: APIClient | AuthProvider（getAccessToken）, API Gateway（外部） |
| FC: AuthProvider | Cognito（外部） |

---

## データフロー図

### フロー 1: ダメ要素入力〜スコア取得

```
[ユーザー]
  |
  | HTTP POST /entries  (JWT付き)
  v
[API Gateway]
  |
  v
[Lambda: FastAPI + Mangum]
  |
  +-- AuthMiddleware: JWT検証 → UserContext
  |
  v
[EntryRouter]
  |
  v
[ScoringService]
  |
  +-- EntryRepository.get_recent_entries()  →  [DynamoDB: EntryTable]
  |
  v
[ScoringAgent (Strands Agents)]
  |
  +-- tool: calculate_score()  →  [ScoreCalculator]
  |                                  |
  |                                  +-- phone_score, bath_score, tab_score,
  |                                      gacha_仮score, side_work_score, total
  |                                      + continuity_bonus 判定
  |
  +-- tool: generate_label()   →  [Bedrock: Claude Haiku 4.5]
  |                                  |
  |                                  +-- dame_label (string)
  v
[ScoringService]
  |
  +-- EntryRepository.save_entry()  →  [DynamoDB: EntryTable (PUT)]
  |
  v
[EntryRouter]  →  HTTP 200: ScoredEntryResponse
  |
  v
[Frontend: EntryForm.onSuccess()]
  |
  v
[Frontend: ScoreResultView] → [ShareButton]
```

---

### フロー 2: ランキング取得（偏差値リアルタイム計算）

```
[ユーザー]
  |
  | HTTP GET /rankings?category=gacha&period=this_week  (JWT付き)
  v
[API Gateway]
  |
  v
[Lambda: FastAPI + Mangum]
  |
  +-- AuthMiddleware: JWT検証 → UserContext
  |
  v
[RankingRouter]
  |
  v
[RankingService]
  |
  +-- EntryRepository.get_entries_by_period(period)     →  [DynamoDB: EntryTable (Query)]
  |     └─ 期間内の全ユーザーエントリー取得
  |
  +-- EntryRepository.get_all_gacha_cumulative()        →  [DynamoDB: EntryTable (Scan)]
  |     └─ 全ユーザーの全期間 gacha_amount 累計SUM
  |
  +-- _calculate_gacha_deviation_scores()               [in-memory計算]
  |     └─ 偏差値 → 0〜100スケール変換
  |
  +-- _sort_by_category()                               [in-memory ソート]
  |
  v
[RankingRouter]  →  HTTP 200: RankingResponse
  |
  v
[Frontend: RankingView (TanStack Query)]
```

---

### フロー 3: X シェア

```
[ユーザー: ShareButton クリック]
  |
  v
[FC: ShareButton.buildTweetText()]
  |  (APIコールなし・全データはpropsから)
  v
[window.open("https://twitter.com/intent/tweet?text=...")]
  |
  v
[X 投稿画面（外部サービス）]
```

---

## コミュニケーションパターン

| パターン | 適用箇所 |
|---|---|
| REST / HTTPS | Frontend ↔ API Gateway ↔ Lambda |
| Depends (FastAPI DI) | AuthMiddleware → Router → Service |
| Repository Pattern | Service → Repository → DynamoDB |
| Strands Agents ツール呼び出し | ScoringAgent → ScoreCalculator, Bedrock |
| React Context | AuthProvider → 全 FC |
| TanStack Query (useMutation) | EntryForm → APIClient |
| TanStack Query (useQuery) | RankingView → APIClient |

---

## DynamoDB テーブル設計（概要）

### EntryTable
| 属性 | 型 | 説明 |
|---|---|---|
| PK: `user_id` | String | Cognito sub |
| SK: `date` | String | `YYYY-MM-DD` |
| `phone_hours` | Number | スマホ使用時間 |
| `bath_skip_count` | Number | 風呂キャン回数 |
| `tab_count` | Number | タブ数 |
| `gacha_amount` | Number | 課金額（円）※生データ保存 |
| `side_work_minutes` | Number | 内職時間 |
| `meeting_minutes` | Number | 会議合計時間 |
| `scores` | Map | カテゴリ別スコア + total |
| `dame_label` | String | LLM 生成ラベル |
| `continuity_bonus` | List | ボーナス適用カテゴリ名 |
| `created_at` | String | ISO8601 タイムスタンプ |

**アクセスパターン:**
1. `get_recent_entries(user_id, days=3)` → PK=user_id, SK >= 3日前 (Query)
2. `save_entry` → PK=user_id, SK=today (PutItem)
3. `get_entries_by_period(period)` → GSI: date-index (Query by date range)
4. `get_all_gacha_cumulative()` → 全件 Scan + gacha_amount 集計

**GSI: DateIndex**
- PK: `date`（ランキング集計時の期間フィルター用）
- SK: `user_id`
