# Components — ダメ人間ランキング

## バックエンドコンポーネント（Python 3.12 / FastAPI / Lambda）

### BC-01: AuthMiddleware
| 項目 | 内容 |
|---|---|
| 場所 | `backend/api/middleware/auth.py` |
| 責務 | Cognito JWT トークンの検証・ユーザーコンテキストの抽出 |
| インターフェース | FastAPI Depends() で全エンドポイントに注入 |

**主な責務:**
- Authorization ヘッダーから Bearer トークンを取得
- Cognito の JWKS エンドポイントで署名検証
- トークンから `sub`（user_id）・メールアドレスを抽出してリクエストコンテキストに付与
- 無効トークンには 401 を返す

---

### BC-02: EntryRouter
| 項目 | 内容 |
|---|---|
| 場所 | `backend/api/routers/entry.py` |
| 責務 | ダメ要素入力の REST エンドポイント定義・リクエスト受け付け |
| インターフェース | `POST /entries`, `GET /entries/today` |

**主な責務:**
- リクエストボディのバリデーション（Pydantic）
- ScoringService へ処理を委譲
- レスポンスの組み立て・返却

---

### BC-03: RankingRouter
| 項目 | 内容 |
|---|---|
| 場所 | `backend/api/routers/ranking.py` |
| 責務 | ランキング取得の REST エンドポイント定義 |
| インターフェース | `GET /rankings` |

**主な責務:**
- クエリパラメータ（category, period）のバリデーション
- RankingService へ処理を委譲
- レスポンスの組み立て・返却

---

### BC-04: ScoringAgent
| 項目 | 内容 |
|---|---|
| 場所 | `backend/scoring/agent.py` |
| 責務 | Strands Agents を使ったスコア計算＋ダメラベル生成の統合エージェントフロー |
| インターフェース | `run(entry_data: EntryInput) → ScoredEntry` |

**主な責務:**
- Strands Agents エージェントの初期化（Bedrock Claude Haiku 4.5）
- Tool 1: `calculate_score` — スコア計算ロジックを呼び出す
- Tool 2: `generate_label` — Bedrock へプロンプトを送りラベルを生成
- エージェントフローの実行（calculate_score → generate_label）
- タイムアウト時のフォールバックラベル返却

---

### BC-05: ScoreCalculator
| 項目 | 内容 |
|---|---|
| 場所 | `backend/scoring/calculator.py` |
| 責務 | 各カテゴリのスコア計算・継続性ボーナス付与（純粋なビジネスロジック） |
| インターフェース | ScoringAgent の tool として呼び出される |

**主な責務:**
- 各カテゴリスコアの計算（100点満点）
- 会議中の別作業時間スコア = min(内職時間 / 会議合計時間 × 100, 100)
- 継続性ボーナスの判定（過去3日連続入力確認・+10点加算）
- 総合スコア（全カテゴリ平均）の算出
- ※偏差値計算（ソシャゲ課金額）は RankingService が担当

---

### BC-06: EntryRepository
| 項目 | 内容 |
|---|---|
| 場所 | `backend/scoring/repository.py` |
| 責務 | DynamoDB EntryTable の読み書きを抽象化 |
| インターフェース | ScoringService・RankingService から呼び出される |

**主な責務:**
- エントリーの保存（1ユーザー1日1レコード、上書き更新）
- 当日エントリーの取得（継続性ボーナス判定用の過去3日分を含む）
- ランキング集計用クエリ（期間フィルター付き全ユーザーエントリー取得）
- 偏差値計算用の全ユーザー累計課金額取得

---

### BC-07: RankingService
| 項目 | 内容 |
|---|---|
| 場所 | `backend/ranking/service.py` |
| 責務 | ランキングの集計・偏差値のリアルタイム計算・ソート |
| インターフェース | RankingRouter から呼び出される |

**主な責務:**
- EntryRepository から指定期間・カテゴリのデータ取得
- ソシャゲ課金額の偏差値リアルタイム計算（全ユーザーの累計SUM → 平均・標準偏差 → 偏差値 → 0〜100スケール）
- ユーザーが1人の場合の偏差値フォールバック（スコア=50）
- カテゴリ別または総合スコアでランキングソート
- 自分のエントリーにフラグ付与

---

## フロントエンドコンポーネント（Next.js / TypeScript / TanStack Query）

### FC-01: AuthProvider
| 項目 | 内容 |
|---|---|
| 場所 | `frontend/src/providers/AuthProvider.tsx` |
| 責務 | Cognito 認証状態の管理・JWT トークンの保持・全コンポーネントへの提供 |
| インターフェース | React Context + `useAuth()` hook |

**主な責務:**
- AWS Amplify または `amazon-cognito-identity-js` を使った Cognito 連携
- サインイン・サインアップ・サインアウト・パスワードリセットの処理
- JWT アクセストークンの自動更新
- 認証状態に応じたルーティング制御（未認証 → ログイン画面へ）

---

### FC-02: EntryForm
| 項目 | 内容 |
|---|---|
| 場所 | `frontend/src/components/EntryForm.tsx` |
| 責務 | ダメ要素入力フォームの表示・バリデーション・API 送信 |
| インターフェース | `/` ホーム画面で使用 |

**主な責務:**
- 6フィールド入力（スマホ時間・風呂キャン回数・タブ数・課金額・内職時間・会議時間）
- クライアントサイドバリデーション（数値・範囲チェック）
- TanStack Query `useMutation` で `POST /entries` を呼び出し
- 送信成功後にスコア・ラベル結果表示画面へ遷移

---

### FC-03: ScoreResultView
| 項目 | 内容 |
|---|---|
| 場所 | `frontend/src/components/ScoreResultView.tsx` |
| 責務 | スコア結果・ダメラベル・継続性ボーナスの表示 |
| インターフェース | EntryForm の送信成功後に表示 |

**主な責務:**
- 総合スコアおよびカテゴリ別スコアのビジュアル表示（スコアバー）
- LLM 生成ダメラベルの表示
- 継続性ボーナスが適用されたカテゴリの表示
- ShareButton への連携（スコア・ラベルを props で渡す）

---

### FC-04: RankingView
| 項目 | 内容 |
|---|---|
| 場所 | `frontend/src/components/RankingView.tsx` |
| 責務 | カテゴリ別タブ切り替え・期間フィルター付きランキング表示 |
| インターフェース | `/ranking` ページ |

**主な責務:**
- カテゴリタブ切り替え（総合・スマホ依存度・風呂キャン・タブ・ソシャゲ・会議内職）
- 期間フィルター選択（当日・今週・全期間）
- TanStack Query `useQuery` でランキング API を呼び出し（タブ/フィルター変更でキャッシュ制御）
- 自分のエントリーを強調表示

---

### FC-05: ShareButton
| 項目 | 内容 |
|---|---|
| 場所 | `frontend/src/components/ShareButton.tsx` |
| 責務 | ランキング結果の X（旧Twitter）テキストシェア |
| インターフェース | ScoreResultView・RankingView から使用 |

**主な責務:**
- スコア・ラベル・順位からツイート文章を生成
- `https://twitter.com/intent/tweet?text=...` を `window.open()` で開く
- ハッシュタグ（`#ダメ人間ランキング`）の付与

---

### FC-06: APIClient
| 項目 | 内容 |
|---|---|
| 場所 | `frontend/src/lib/apiClient.ts` |
| 責務 | バックエンド API への HTTP 呼び出しラッパー |
| インターフェース | TanStack Query hooks から利用 |

**主な責務:**
- Cognito JWT トークンを Authorization ヘッダーに自動付与
- `POST /entries`・`GET /entries/today`・`GET /rankings` のラッパー関数
- エラーレスポンスの統一的なハンドリング
