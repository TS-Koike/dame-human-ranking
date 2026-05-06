# Unit of Work Dependency — ダメ人間ランキング

## ユニット間依存関係マトリクス

| ユニット | 依存先 | 依存種別 |
|---|---|---|
| backend-core | backend/shared/ | コード依存（EntryRepository インポート） |
| backend-ranking | backend/shared/ | コード依存（EntryRepository インポート） |
| backend-ranking | backend-core | API コントラクト依存（共通モデル・Cognito 設定） |
| frontend | backend-core | API 依存（POST /entries, GET /entries/today） |
| frontend | backend-ranking | API 依存（GET /rankings） |
| frontend | Cognito | 認証依存（User Pool 設定） |

---

## 実装順序（並行開発モデル）

```
Phase 0: 共有基盤セットアップ（全ユニット開始前）
  └─ backend/shared/ の作成（EntryRepository, 共有モデル定義）
  └─ DynamoDB テーブル・GSI の作成（EntryTable + DateIndex）
  └─ Cognito User Pool の設定
  └─ API Gateway + Lambda の基本設定

Phase 1: 並行開発（Phase 0 完了後）
  ├─ [Track A] Unit 1: backend-core
  │     └─ AuthMiddleware → EntryRouter → ScoringService → ScoringAgent → ScoreCalculator
  ├─ [Track B] Unit 2: backend-ranking
  │     └─ RankingRouter → RankingService（偏差値計算含む）
  └─ [Track C] Unit 3: frontend
        └─ AuthProvider → EntryForm → ScoreResultView → RankingView → ShareButton
        └─ ※ mockApiClient で先行開発

Phase 2: 統合
  └─ frontend の mockApiClient を apiClient に差し替え
  └─ エンドツーエンドの動作確認
  └─ 統合テスト実行
```

---

## クリティカルパス

```
[DynamoDB + Cognito + API Gateway セットアップ]
              ↓
[backend/shared/ (EntryRepository + 共有モデル)]
              ↓
    ┌─────────┴─────────┐
    ↓                   ↓
[backend-core]    [backend-ranking]
    ↓                   ↓
    └─────────┬─────────┘
              ↓
[frontend 統合（mock → 本物 API に切り替え）]
              ↓
[統合テスト・エンドツーエンド確認]
```

---

## ユニット間インターフェース（API コントラクト）

### backend-core が公開する API
```
POST /entries
  Request:  EntryInput (phone_hours, bath_skip_count, tab_count, gacha_amount, side_work_minutes, meeting_minutes)
  Response: ScoredEntryResponse (scores, total_score, dame_label, continuity_bonus_categories)

GET /entries/today
  Response: EntryResponse | null
```

### backend-ranking が公開する API
```
GET /rankings?category={total|phone|bath|tab|gacha|side_work}&period={today|this_week|all_time}
  Response: RankingResponse (entries: [rank, user_label, score, is_me], my_rank)
```

### backend/shared/ が提供するインターフェース
```python
# EntryRepository のパブリックインターフェース（両ユニットが依存）
save_entry(entry: Entry) -> None
get_today_entry(user_id: str) -> Optional[Entry]
get_recent_entries(user_id: str, days: int) -> list[Entry]
get_entries_by_period(period: RankingPeriod) -> list[Entry]
get_all_gacha_cumulative() -> dict[str, float]
```

---

## 技術的考慮事項

| 考慮点 | 対応方針 |
|---|---|
| Lambda コールドスタート | Mangum + FastAPI の起動時間を最小化（不要な起動時インポート排除） |
| DynamoDB Scan コスト | `get_all_gacha_cumulative()` は全件 Scan → MVPユーザー数は少ないため許容。スケール時は GSI + キャッシュ検討 |
| Strands Agents タイムアウト | 5秒タイムアウト設定 + フォールバックラベル。Lambda タイムアウトは 30秒に設定 |
| 並行開発時の API コントラクト | OpenAPI スキーマを Phase 0 で定義し、frontend の mock がそれに準拠 |
