# Component Methods — ダメ人間ランキング

> 詳細なビジネスロジックは CONSTRUCTION フェーズの Functional Design で定義する。
> ここではメソッドシグネチャ・入出力型・高レベルの目的を定義する。

---

## BC-01: AuthMiddleware

```python
# backend/api/middleware/auth.py

async def verify_cognito_token(
    authorization: str = Header(...)
) -> UserContext:
    """
    Bearer トークンを検証し UserContext を返す。
    無効な場合は HTTPException(401) を送出。
    """

class UserContext(BaseModel):
    user_id: str        # Cognito sub (UUID)
    email: str
    email_prefix: str   # ランキング表示用（例: taro@... → "taro"）
```

---

## BC-02: EntryRouter

```python
# backend/api/routers/entry.py

@router.post("/entries", response_model=ScoredEntryResponse)
async def create_entry(
    body: EntryInput,
    user: UserContext = Depends(verify_cognito_token)
) -> ScoredEntryResponse:
    """当日のダメ要素を受け付け、スコアリングエージェントを起動して結果を返す。"""

@router.get("/entries/today", response_model=Optional[EntryResponse])
async def get_today_entry(
    user: UserContext = Depends(verify_cognito_token)
) -> Optional[EntryResponse]:
    """当日の入力済みエントリーを返す（未入力の場合は null）。"""

class EntryInput(BaseModel):
    phone_hours: float          # スマホ使用時間（時間）
    bath_skip_count: int        # 風呂をサボった回数
    tab_count: int              # 放置タブ数
    gacha_amount: int           # ソシャゲ課金額（円）
    side_work_minutes: int      # 内職時間（分）
    meeting_minutes: int        # 会議合計時間（分）

class ScoredEntryResponse(BaseModel):
    scores: CategoryScores
    total_score: float
    dame_label: str
    continuity_bonus_categories: list[str]  # ボーナス適用カテゴリ名
```

---

## BC-03: RankingRouter

```python
# backend/api/routers/ranking.py

@router.get("/rankings", response_model=RankingResponse)
async def get_ranking(
    category: RankingCategory = Query(default=RankingCategory.TOTAL),
    period: RankingPeriod = Query(default=RankingPeriod.ALL_TIME),
    user: UserContext = Depends(verify_cognito_token)
) -> RankingResponse:
    """指定カテゴリ・期間のランキングを返す。自分のエントリーにフラグを付与。"""

class RankingCategory(str, Enum):
    TOTAL = "total"
    PHONE = "phone"
    BATH = "bath"
    TAB = "tab"
    GACHA = "gacha"
    SIDE_WORK = "side_work"

class RankingPeriod(str, Enum):
    TODAY = "today"
    THIS_WEEK = "this_week"
    ALL_TIME = "all_time"

class RankingEntry(BaseModel):
    rank: int
    user_label: str         # メールプレフィックス（例: "taro"）
    score: float
    is_me: bool             # 自分のエントリーか否か

class RankingResponse(BaseModel):
    category: RankingCategory
    period: RankingPeriod
    entries: list[RankingEntry]
    my_rank: Optional[int]
```

---

## BC-04: ScoringAgent

```python
# backend/scoring/agent.py

class ScoringAgent:
    def __init__(self, bedrock_client: BedrockClient):
        """Strands Agents エージェントを初期化（Claude Haiku 4.5, ap-northeast-1）。"""

    async def run(
        self,
        entry_input: EntryInput,
        user_id: str,
        past_entries: list[Entry]   # 継続性ボーナス判定用の過去3日分
    ) -> ScoredEntry:
        """
        エージェントフロー実行:
          1. calculate_score ツールでスコア計算
          2. generate_label ツールでラベル生成
        タイムアウト(5秒)時はフォールバックラベルを使用。
        """

    @tool
    def calculate_score(self, entry_data: dict, past_entries: list[dict]) -> dict:
        """ScoreCalculator を呼び出してスコア計算結果を返す Strands tool。"""

    @tool
    def generate_label(self, scores: dict) -> str:
        """Bedrock Claude Haiku 4.5 にプロンプトを送りダメラベルを生成する Strands tool。"""
```

---

## BC-05: ScoreCalculator

```python
# backend/scoring/calculator.py

class ScoreCalculator:
    def calculate_category_scores(
        self,
        entry: EntryInput
    ) -> CategoryScores:
        """
        各カテゴリのスコアを計算（0〜100点）。
        ソシャゲ課金額は仮スコア（偏差値計算は RankingService が担当）。
        """

    def calculate_meeting_score(
        self,
        side_work_minutes: int,
        meeting_minutes: int
    ) -> float:
        """min(内職時間 / 会議合計時間 × 100, 100)。会議合計時間=0 の場合は 0。"""

    def apply_continuity_bonus(
        self,
        scores: CategoryScores,
        past_entries: list[Entry]
    ) -> tuple[CategoryScores, list[str]]:
        """
        過去3日連続入力があるカテゴリに +10点ボーナスを適用（上限100点）。
        Returns: 更新後スコア, ボーナス適用カテゴリ名のリスト
        """

    def calculate_total_score(self, scores: CategoryScores) -> float:
        """全カテゴリの単純平均を返す。"""

class CategoryScores(BaseModel):
    phone: float
    bath: float
    tab: float
    gacha: float        # ソシャゲ: 初期は他カテゴリと同様の仮スコア
    side_work: float
    total: float
```

---

## BC-06: EntryRepository

```python
# backend/scoring/repository.py

class EntryRepository:
    def save_entry(self, entry: Entry) -> None:
        """エントリーを DynamoDB に保存（PK=user_id, SK=date, 上書き更新）。"""

    def get_today_entry(self, user_id: str) -> Optional[Entry]:
        """当日のエントリーを取得。"""

    def get_recent_entries(self, user_id: str, days: int = 3) -> list[Entry]:
        """直近 N 日分のエントリーを取得（継続性ボーナス判定用）。"""

    def get_entries_by_period(
        self,
        period: RankingPeriod
    ) -> list[Entry]:
        """全ユーザーの指定期間エントリーを取得（ランキング集計用）。"""

    def get_all_gacha_cumulative(self) -> dict[str, float]:
        """
        全ユーザーの全期間累計課金額 SUM を返す。
        Returns: {user_id: cumulative_gacha_amount}
        偏差値計算のためリアルタイムに全件集計。
        """
```

---

## BC-07: RankingService

```python
# backend/ranking/service.py

class RankingService:
    def get_ranking(
        self,
        category: RankingCategory,
        period: RankingPeriod,
        current_user_id: str
    ) -> RankingResponse:
        """
        ランキング取得のメインメソッド。
        1. EntryRepository から期間内エントリーを取得
        2. ソシャゲ課金額の偏差値をリアルタイム計算
        3. カテゴリ別スコアで降順ソート
        4. 自分のエントリーにフラグ付与
        """

    def _calculate_gacha_deviation_scores(
        self,
        cumulative_sums: dict[str, float]
    ) -> dict[str, float]:
        """
        偏差値計算: (個人SUM - 全ユーザー平均) / 標準偏差 × 10 + 50
        0〜100 にスケール（偏差値30→0点, 偏差値70→100点）。
        ユーザー1人の場合は全員 50 を返す。
        Returns: {user_id: gacha_score}
        """
```

---

## FC-01: AuthProvider

```typescript
// frontend/src/providers/AuthProvider.tsx

interface AuthContextValue {
  user: CognitoUser | null;
  isAuthenticated: boolean;
  isLoading: boolean;
  signIn: (email: string, password: string) => Promise<void>;
  signUp: (email: string, password: string) => Promise<void>;
  signOut: () => Promise<void>;
  getAccessToken: () => Promise<string>;  // APIClient が使用
}

export function useAuth(): AuthContextValue
```

---

## FC-02: EntryForm

```typescript
// frontend/src/components/EntryForm.tsx

interface EntryFormValues {
  phoneHours: number;
  bathSkipCount: number;
  tabCount: number;
  gachaAmount: number;
  sideWorkMinutes: number;
  meetingMinutes: number;
}

// useMutation hook（TanStack Query）
function useCreateEntry(): UseMutationResult<ScoredEntryResponse, Error, EntryFormValues>

// コンポーネント props
interface EntryFormProps {
  onSuccess: (result: ScoredEntryResponse) => void;
}
```

---

## FC-03: ScoreResultView

```typescript
// frontend/src/components/ScoreResultView.tsx

interface ScoreResultViewProps {
  result: ScoredEntryResponse;
  userRank?: number;   // ランキング順位（取得できれば表示）
}

interface ScoredEntryResponse {
  scores: CategoryScores;
  totalScore: number;
  dameLabel: string;
  continuityBonusCategories: string[];
}
```

---

## FC-04: RankingView

```typescript
// frontend/src/components/RankingView.tsx

// useQuery hook（TanStack Query）
function useRanking(
  category: RankingCategory,
  period: RankingPeriod
): UseQueryResult<RankingResponse, Error>

interface RankingViewProps {
  currentUserId: string;
}
```

---

## FC-05: ShareButton

```typescript
// frontend/src/components/ShareButton.tsx

interface ShareButtonProps {
  totalScore: number;
  dameLabel: string;
  rank?: number;
}

function buildTweetText(props: ShareButtonProps): string
// 例: "私のダメ人間スコアは73点！称号：こたつの賢者 🥇ランキング5位 #ダメ人間ランキング"

function openXShare(text: string): void
// window.open(`https://twitter.com/intent/tweet?text=${encodeURIComponent(text)}`)
```

---

## FC-06: APIClient

```typescript
// frontend/src/lib/apiClient.ts

async function createEntry(input: EntryFormValues): Promise<ScoredEntryResponse>
async function getTodayEntry(): Promise<EntryResponse | null>
async function getRanking(category: RankingCategory, period: RankingPeriod): Promise<RankingResponse>

// 内部: Authorization ヘッダーに Cognito JWT を自動付与
async function apiFetch<T>(path: string, options?: RequestInit): Promise<T>
```
