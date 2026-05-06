# Services — ダメ人間ランキング

## SV-01: ScoringService

| 項目 | 内容 |
|---|---|
| 場所 | `backend/scoring/service.py` |
| 責務 | エントリー受付から ScoringAgent 起動・結果保存までのオーケストレーション |
| 呼び出し元 | EntryRouter |
| 呼び出し先 | EntryRepository, ScoringAgent |

### フロー

```
EntryRouter
  └─ ScoringService.process_entry(entry_input, user_context)
        ├─ EntryRepository.get_recent_entries(user_id, days=3)  [継続性ボーナス判定用]
        ├─ ScoringAgent.run(entry_input, user_id, past_entries)
        │     ├─ [Strands tool] ScoreCalculator.calculate_category_scores()
        │     ├─ [Strands tool] ScoreCalculator.apply_continuity_bonus()
        │     └─ [Strands tool] Bedrock Claude Haiku 4.5 → dame_label
        └─ EntryRepository.save_entry(scored_entry)
              └─ DynamoDB PUT (user_id + date, 上書き)
```

### インターフェース

```python
class ScoringService:
    async def process_entry(
        self,
        entry_input: EntryInput,
        user: UserContext
    ) -> ScoredEntry:
        """
        エントリーを受け付け、スコアリングエージェントを実行し、
        結果を DynamoDB に保存して返す。
        """
```

### 注意点
- ScoringAgent のタイムアウト（5秒）は ScoringService レベルで制御
- タイムアウト時は dame_label にフォールバック文字列を使用して保存を継続

---

## SV-02: RankingService

| 項目 | 内容 |
|---|---|
| 場所 | `backend/ranking/service.py` |
| 責務 | ランキング集計・偏差値リアルタイム計算・返却 |
| 呼び出し元 | RankingRouter |
| 呼び出し先 | EntryRepository |

### フロー

```
RankingRouter
  └─ RankingService.get_ranking(category, period, current_user_id)
        ├─ EntryRepository.get_entries_by_period(period)         [期間内全ユーザーエントリー]
        ├─ EntryRepository.get_all_gacha_cumulative()            [偏差値計算用・全期間累計]
        ├─ _calculate_gacha_deviation_scores(cumulative_sums)    [偏差値→0-100スケール]
        ├─ _merge_gacha_scores(entries, deviation_scores)        [各エントリーのgachaスコア更新]
        ├─ _sort_by_category(entries, category)                  [カテゴリ別降順ソート]
        └─ _build_response(sorted_entries, current_user_id)      [is_me フラグ・rank 付与]
```

### 偏差値計算の詳細

```
全ユーザーの累計課金額 cumulative_sums: dict[user_id, float]

mean = sum(cumulative_sums.values()) / len(cumulative_sums)
std  = sqrt(sum((v - mean)^2 for v in cumulative_sums.values()) / len(cumulative_sums))

if std == 0 (全員同額 or ユーザー1人):
    deviation_score[user_id] = 50.0  # 全員フラット

else:
    deviation = (cumulative_sums[user_id] - mean) / std * 10 + 50
    # 偏差値30 → 0点, 偏差値70 → 100点 でスケール
    score = clamp((deviation - 30) / (70 - 30) * 100, 0, 100)
```

---

## サービス間の責務境界

| 責務 | ScoringService | RankingService |
|---|---|---|
| スコア計算 | ✅（ScoringAgent経由） | ❌ |
| 偏差値計算 | ❌（仮スコアのみ保存） | ✅（リアルタイム） |
| DynamoDB 書き込み | ✅ | ❌ |
| DynamoDB 読み込み | ✅（過去3日） | ✅（期間内全ユーザー） |
| LLM ラベル生成 | ✅（ScoringAgent経由） | ❌ |
| ランキングソート | ❌ | ✅ |

> **設計上の注意**: DynamoDB に保存されるソシャゲ課金額は「入力額（円）」のみ。  
> 偏差値スコアはランキング取得時にリアルタイム計算するため、過去の入力データを再計算し直す必要がない。
