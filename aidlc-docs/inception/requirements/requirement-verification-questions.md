# Requirements Verification Questions — ダメ人間ランキング

`inputs/vision.md` と `inputs/tech-env.md` の内容を分析しました。
以下の質問に回答してください。各質問の `[Answer]:` タグの後に選択肢の文字（A, B, C ...）を記入してください。

---

## Question 1
スマホ依存度は「自動取得」とありますが、WebアプリケーションはOS レベルのスクリーンタイムにアクセスできません。どのように取得しますか？

A) ユーザーが手動でスクリーンタイムを確認して入力する（他のダメ要素と同様の自己申告）
B) スマホのスクリーンタイムAPIを使用したネイティブアプリ連携（MVPスコープ外になる可能性あり）
C) 入力フォームに時間数を直接入力させる（自動取得は将来機能として記載のみ）
X) Other (please describe after [Answer]: tag below)

[Answer]: C

---

## Question 2
認証なし（性善説）の設計において、ユーザーをどのように識別しますか？（ランキング表示と複数ユーザー比較に必要）

A) ニックネームを入力させる（セッションまたはlocalStorageで保持）
B) 匿名UUID を自動生成してlocalStorageに保存する
C) ニックネーム + 任意のアバターアイコン選択
X) Other (please describe after [Answer]: tag below)

[Answer]: X ユーザーは識別できるようにしてください、Cognito認証とかにしましょう

---

## Question 3
スコアの重み付けについて、vision.mdに「継続してダメなものを重み付けする」とありますが、継続性はどの期間単位で判定しますか？

A) 週単位（例：3週連続でランキングトップ10に入ると重み付けボーナス）
B) 日単位（例：3日連続で同じダメ行動を記録すると加点）
C) 入力回数累計（例：累計入力回数が多いカテゴリに重み付けボーナス）
D) MVPでは継続性ボーナスは実装せず、シンプルに各カテゴリの直近の値のみでスコア計算する
X) Other (please describe after [Answer]: tag below)

[Answer]: B

---

## Question 4
ランキングの集計期間はどのように設定しますか？

A) リアルタイム（全期間の入力データを累計）
B) 日次リセット（当日の入力のみ集計）
C) 週次リセット（今週の入力のみ集計）
D) ユーザーが期間を選択できる（当日 / 今週 / 全期間）
X) Other (please describe after [Answer]: tag below)

[Answer]: D

---

## Question 5
ダメラベルのスコア帯について、vision.mdに「0点→二宮金次郎、70点→こたつの賢者、100点→悟りを開いたもの」の例があります。スコア帯の境界値をどう設定しますか？

A) 5段階（0-20, 21-40, 41-60, 61-80, 81-100）でLLMがラベル生成
B) 10段階（10点刻み）でLLMがラベル生成
C) 固定のラベルセット（LLMを使わず事前定義したラベルをスコアに応じて表示）
D) AIに任せる（Bedrock/LLMがスコアと要素に応じてラベルをリアルタイム生成）
X) Other (please describe after [Answer]: tag below)

[Answer]: D

---

## Question 6
X（旧Twitter）共有機能について、どの形式を優先しますか？

A) テキストのみ（X Share URLでツイート文章を生成）
B) OGP画像生成 + テキスト（S3に画像保存してリンクをツイート）
C) 両方実装（ユーザーが選択できる）
X) Other (please describe after [Answer]: tag below)

[Answer]: A

---

## Question 7
ランキング表示画面について、どのような構成を想定しますか？

A) 総合ランキングのみ（全ダメ要素の合計スコアでランキング）
B) カテゴリ別ランキング + 総合ランキング（vision.mdの「カテゴリごとのランキングページ」に対応）
C) カテゴリ別タブ切り替え（総合 / スマホ依存度 / 風呂キャン / タブ / ソシャゲ / 会議内職）
X) Other (please describe after [Answer]: tag below)

[Answer]: C

---

## Question 8
データの保持期間について、vision.mdに「過去履歴の長期保存はMVPスコープ外」とあります。データは何日間保持しますか？

A) 当日のデータのみ（毎日リセット）
B) 直近7日間
C) 直近30日間（DynamoDB TTLで自動削除）
D) 削除しない（無期限保持、ただし長期保存機能としてのUIはMVPスコープ外）
X) Other (please describe after [Answer]: tag below)

[Answer]: C

---

## Question 9 — Extension: Security Baseline
セキュリティ拡張ルールをこのプロジェクトに適用しますか？

A) Yes — セキュリティルールをブロッキング制約として適用（本番グレードのアプリケーション向け）
B) No — セキュリティルールをスキップ（PoC・プロトタイプ・実験的プロジェクト向け）
X) Other (please describe after [Answer]: tag below)

[Answer]: B

---

## Question 10 — Extension: Property-Based Testing
プロパティベーステスト（PBT）ルールをこのプロジェクトに適用しますか？（スコア計算ロジックなどのビジネスロジックに有効）

A) Yes — PBTルールをブロッキング制約として適用（ビジネスロジック・データ変換・シリアライゼーション・ステートフルコンポーネントを持つプロジェクト向け）
B) Partial — 純粋関数とシリアライゼーションのラウンドトリップのみにPBTルールを適用
C) No — PBTルールをスキップ（シンプルなCRUDアプリ・UIのみのプロジェクト・重要なビジネスロジックを持たない薄い統合レイヤー向け）
X) Other (please describe after [Answer]: tag below)

[Answer]: C
