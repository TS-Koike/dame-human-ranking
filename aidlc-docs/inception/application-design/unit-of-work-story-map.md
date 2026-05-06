# Unit of Work Story Map — ダメ人間ランキング

## ストーリー → ユニット マッピング

| ストーリーID | タイトル | backend-core | backend-ranking | frontend |
|---|---|---|---|---|
| US-0-1 | アカウント作成・ログイン | ✅（Cognito設定・JWT検証） | | ✅（AuthProvider・サインイン/アップUI） |
| US-1-1 | ダメ要素入力・スコア確認 | ✅（EntryRouter・ScoringService） | | ✅（EntryForm・ScoreResultView） |
| US-1-2 | LLMダメラベルで笑える | ✅（ScoringAgent・generate_label tool） | | ✅（ScoreResultView ラベル表示） |
| US-1-3 | 継続性ボーナス反映 | ✅（ScoreCalculator・continuity bonus） | | ✅（ScoreResultView ボーナス表示） |
| US-2-1 | 全ユーザーランキング確認 | | ✅（RankingService・総合集計） | ✅（RankingView 総合タブ） |
| US-2-2 | カテゴリ別ランキング確認 | | ✅（RankingService・カテゴリフィルター） | ✅（RankingView タブ切り替え） |
| US-2-3 | 集計期間切り替え | | ✅（RankingService・period フィルター） | ✅（RankingView 期間選択） |
| US-3-1 | ダメラベル・スコアを笑う | ✅（ScoringAgent・ラベル生成） | | ✅（ScoreResultView） |
| US-3-2 | Xにテキストシェア | | | ✅（ShareButton） |

---

## ユニット別ストーリー担当

### backend-core が実装するストーリー要素
| ストーリーID | 実装内容 |
|---|---|
| US-0-1 | Cognito JWT 検証（AuthMiddleware）、AuthMiddleware の FastAPI 統合 |
| US-1-1 | `POST /entries` エンドポイント、ScoringService フロー、EntryRepository.save_entry() |
| US-1-2 | ScoringAgent の `generate_label` tool、Bedrock Claude Haiku 4.5 連携 |
| US-1-3 | ScoreCalculator.apply_continuity_bonus()、EntryRepository.get_recent_entries() |
| US-3-1 | US-1-2 と同一実装で対応 |

### backend-ranking が実装するストーリー要素
| ストーリーID | 実装内容 |
|---|---|
| US-2-1 | `GET /rankings?category=total`、RankingService 総合スコアソート |
| US-2-2 | `GET /rankings?category={phone\|bath\|tab\|gacha\|side_work}`、カテゴリ別スコアソート |
| US-2-3 | `GET /rankings?period={today\|this_week\|all_time}`、期間フィルター、RankingService._calculate_gacha_deviation_scores() |

### frontend が実装するストーリー要素
| ストーリーID | 実装内容 |
|---|---|
| US-0-1 | AuthProvider、サインイン/サインアップ画面、ルーティング制御 |
| US-1-1 | EntryForm（6フィールド）、useMutation、バリデーション、送信後遷移 |
| US-1-2 | ScoreResultView（ダメラベル表示エリア）、ラベルのビジュアルデザイン |
| US-1-3 | ScoreResultView（継続性ボーナス適用カテゴリの表示） |
| US-2-1 | RankingView（総合タブ）、useQuery、自分のエントリー強調表示 |
| US-2-2 | RankingView（カテゴリタブ切り替え） |
| US-2-3 | RankingView（期間フィルターUI） |
| US-3-1 | ScoreResultView（全スコア・ラベルのまとめ表示） |
| US-3-2 | ShareButton（ツイート文章生成・X Share URL オープン） |

---

## カバレッジ確認

| チェック項目 | 結果 |
|---|---|
| 全ストーリー（US-0-1 〜 US-3-2）がいずれかのユニットに割り当てられているか | ✅ 9/9 |
| FR-01〜FR-06 が全てカバーされているか | ✅ |
| 3ユニット全てにストーリーが存在するか | ✅ |
| ShareButton（US-3-2）がカバーされているか | ✅ frontend |
| 偏差値計算（FR-03-3）がカバーされているか | ✅ backend-ranking |
| 継続性ボーナス（FR-03-6）がカバーされているか | ✅ backend-core |

---

## 並行開発フェーズのストーリー実行順序

```
Phase 0 (基盤):
  └─ US-0-1 の Cognito 設定・DynamoDB・API Gateway セットアップ

Phase 1 (並行):
  Track A (backend-core):  US-1-1 → US-1-2 → US-1-3
  Track B (backend-ranking): US-2-1 → US-2-2 → US-2-3
  Track C (frontend mock):  US-0-1 → US-1-1 → US-1-2 → US-1-3
                             → US-2-1 → US-2-2 → US-2-3 → US-3-1 → US-3-2

Phase 2 (統合):
  └─ frontend mock → 本物 API に切り替え
  └─ 全ストーリーのエンドツーエンド確認
```
