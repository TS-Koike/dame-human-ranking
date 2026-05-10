# Inception Review — ダメ人間ランキング

本書は、AWS Summit Japan 2026 AI-DLC ハッカソン書類審査に先立って、本リポジトリの Inception フェーズ成果物に対して実施した自己レビューの結果と改善計画を整理したものである。

## ハッカソン公式評価軸

書類審査の評価軸は以下の4点である（[ハッカソン応募ページ](https://pages.awscloud.com/summit-japan-2026-hackathon-reg.html) 及び [aidlc-workflows ハンズオン記事](https://zenn.dev/aws_japan/articles/aidlc-workflows) より）。本書の改善トピックはこの4軸への寄与を基準に分類している。

| # | 評価軸 |
|---|---|
| 1 | ビジネス意図 (Intent) の明確さ |
| 2 | Unit 分解の適切さ |
| 3 | 創造性とテーマ適合性（「人をダメにする」への適合） |
| 4 | ドキュメントの品質 |

---

## 改善トピック一覧

優先度区分: **P0 = 必須** / **P1 = 強く推奨** / **P2 = 余力があれば** / **P3 = 任意**

### A. Intent / 創造性（評価軸 1, 3）

- [ ] **A-1 [P0] 「両刃のゲーミフィケーション」設計思想を Intent に明文化**  
  現状: `inputs/vision.md` および `aidlc-docs/inception/requirements/requirements.md` の Intent Analysis Summary では本サービスが「ダメ要素の可視化ツール」として記述されており、ハッカソンテーマ「人をダメにする」への適合性についての言語化が含まれていない。  
  改善案: 同一のランキング機構が「上位を狙う層によるダメ行動の加速」と「下位を狙う層による自己客観視」の二方向に作用する **両刃のゲーミフィケーション** という設計思想を Intent セクションに追記する。前者をデフォルトの設計意図として位置づけ、ラベル生成・X 共有・煽り表現等が前者の動機を強化する装置であることを併記することで、テーマ適合性を担保する。  
  影響範囲: `inputs/vision.md`, `aidlc-docs/inception/requirements/requirements.md`  
  推奨ブランチ: `feature/intent-meta-narrative`

- [ ] **A-2 [P0] 計測項目5要素の選定理由を MECE に整理（必要に応じて差し替え）**  
  現状: 初版 vision 策定時に経験則で選定した5項目（スマホ依存度・風呂キャン・タブ放置・ソシャゲ課金・会議内職）について、選定理由および本サービスのテーマ適合性との対応関係がドキュメント上に明記されていない。また、ソシャゲ課金額は他項目と比較して実装コスト（偏差値リアルタイム計算・全件 Scan 等）が高い割に「個人のダメさ」との直結性が弱い側面がある。  
  改善案: 5項目を「ダメさのドメイン」（デジタル耽溺 / 整理整頓欠如 / 衛生軽視 / 金銭浪費 / 仕事怠慢）にマッピングし、ドメインを網羅していることを Vision/Requirements に明記する。あわせて、ソシャゲ課金額の差し替え（例: 二度寝回数、平日昼酒、コンビニ食連続日数）を検討し、実装コストとテーマ寄与のバランスを再評価する。  
  影響範囲: `inputs/vision.md`, `requirements.md` FR-02 / FR-03 / NFR-05、項目差し替えを行う場合は `services.md`（偏差値計算）, `components.md`, `component-methods.md` も連動修正  
  推奨ブランチ: `feature/dame-categories-mece`

- [ ] **A-3 [P0] 会議カテゴリでフリーランス利用時にスコアが固定化される問題の解消**  
  現状: `requirements.md` FR-03-4 の定義により、会議合計時間が0の場合は会議内職スコアが0となる。これにより、ペルソナ3「山田タロウ（フリーランス・会議なし）」のようなユーザーは恒常的に低スコアとなり、「ダメさが顕著なユーザーほどスコアが低くなる」というテーマ意図と逆方向の挙動が発生する。  
  改善案: 当該カテゴリを「対象外」として扱える入力モードを設け、総合スコア算出から除外する（除外時は他カテゴリの単純平均を総合スコアとする）。または、会議の発生しないユーザー向けの代替入力カテゴリを定義する。  
  影響範囲: `requirements.md` FR-03-4 / FR-03-5, `personas.md` ペルソナ3, `stories.md` US-1-1, `application-design/component-methods.md` の `calculate_meeting_score` および `calculate_total_score`  
  推奨ブランチ: `feature/freelance-fairness`

---

### B. Unit 分解（評価軸 2）

- [ ] **B-1 [P2] 単一 Lambda 構成の意思決定根拠の明示**  
  現状: `application-design.md` 主要設計判断 #5 では「シンプルな構成」を採用理由として記述しているが、Bedrock 呼び出しを含む `/entries` と純粋集計の `/rankings` を同一 Lambda 上で実行することの是非（コールドスタート、タイムアウト設定、IAM 権限粒度、デプロイ単位）に関する検討プロセスが残されていない。  
  改善案: 分離構成も検討した上で単一構成を選定した根拠を、上記4観点で簡潔に追記する。  
  影響範囲: `application-design.md`  
  推奨ブランチ: `feature/lambda-rationale`

---

### C. ドキュメント品質（評価軸 4）

- [ ] **C-1 [P0] README.md の作成**  
  現状: リポジトリ直下に README.md が配置されておらず、リポジトリを最初に開いた読み手に対するプロジェクト概要および各ドキュメントへの導線が存在しない。  
  改善案: 「サービス概要」「設計思想（両刃のゲーミフィケーション）」「主要機能」「技術スタック」「リポジトリ構造（`aidlc-docs/` 配下への導線）」「チームメンバー」をリポジトリ直下の README.md に整理する。あわせて Mermaid によるアーキテクチャ図を1枚埋め込む。  
  推奨ブランチ: `feature/readme`

- [ ] **C-2 [P1] アーキテクチャ図および体験フロー図（Mermaid）の追加**  
  現状: 設計ドキュメント内のフロー記述は ASCII テキストに留まっており、視覚的な把握補助情報が含まれていない。  
  改善案: 以下のいずれか複数を Mermaid 形式で追加する。  
  (a) AWS 構成図（API Gateway / Lambda / DynamoDB / Cognito / Bedrock）  
  (b) ユーザー体験フロー図（入力 → スコア → ランキング → X 共有）  
  (c) ユーザーストーリーマップ図  
  影響範囲: `application-design.md`, `component-dependency.md`, `unit-of-work.md`, README.md  
  推奨ブランチ: `feature/diagrams`

- [ ] **C-3 [P2] ドキュメント間相互リンクの強化**  
  現状: `application-design.md` 等で他ファイルを参照している箇所が相対リンクではなく単なるファイル名表記となっており、リポジトリ閲覧時のナビゲーション性が低い。  
  改善案: Markdown 内の他ファイル参照を相対リンクに統一し、`aidlc-docs/inception/` 配下に簡易的な目次 README.md を追加する。  
  推奨ブランチ: `feature/cross-links`

---

### D. 整合性 / 細部（評価軸 1, 4）

- [ ] **D-1 [P0] 要件文書内の整合性問題の一括解消（5件）**  
  本トピックでは以下の整合性問題を一括で解消する。  
  - データ保持期間: `requirements.md` の Q8（直近30日間 + DynamoDB TTL）と NFR-05-1（永続）の記述が両立しない  
  - 偏差値計算（FR-03-3、全期間累計 SUM）と期間フィルター（FR-05-2、当日 / 今週 / 全期間）の関係が定義されていない  
  - 「総合」ランキングを当日以外の期間で集計する際の集計ロジック（平均 / 最大 / 最新等）が未定義  
  - 継続性ボーナスの起点が要件 FR-03-6 と受入基準 US-1-3 で食い違っている可能性がある  
  - タイムゾーンの定義が全文書を通じて存在しない（「当日」「今週」「3日連続」が JST 基準であるかが不明）  

  影響範囲: `requirements.md`, `stories.md` US-1-3 / US-2-3, `services.md`（偏差値計算）, `component-dependency.md`（DynamoDB スキーマの date 型定義）  
  推奨ブランチ: `feature/req-consistency-fix`

- [ ] **D-2 [P1] メールアドレスプレフィックス公開からニックネーム必須化への変更**  
  現状: `requirements.md` FR-05-4 および `application-design/component-methods.md` の `UserContext.email_prefix` の定義により、メールアドレスのローカルパート前半が全ユーザー間ランキング上で公開される設計となっている。同僚・知人間での利用時にユーザー特定リスクが残るため、本サービスがエンドユーザーの自己開示に依拠する性質と整合しない。  
  改善案: Cognito サインアップ時にニックネームを必須入力とし、ランキング表示はニックネームを使用する設計に変更する。  
  影響範囲: `requirements.md` FR-01 / FR-05, `stories.md` US-0-1 / US-2-1, `application-design/components.md` BC-01, `component-methods.md` の `UserContext` および `RankingEntry`  
  推奨ブランチ: `feature/privacy-nickname`

- [ ] **D-3 [P3] `aidlc-state.md` 内の Workspace Root パス表記の正規化**  
  現状: `aidlc-docs/aidlc-state.md` の `Workspace Root` フィールドにチームメンバー個人のローカル絶対パス（Windows 形式）が記録されている。  
  改善案: リポジトリ名相対の表記、または記述自体の削除に変更する。  
  推奨ブランチ: `feature/state-path-cleanup`

---

## ブランチ運用方針

- 1トピック = 1ブランチ = 1プルリクエストを基本単位とする（チームレビューの粒度を確保するため）
- 各 PR の description には **What / Why / How (使用した AI-DLC 指示文) / Risks** を記載する。これは AI-DLC を用いた開発体験の振り返り資料としても再利用可能となる
- 全 PR をマージした後、新規セッション（クリーンコンテキスト）にて Inception 成果物全体に対する独立した批評を AI-DLC に依頼し、最終確認とする

---

## AI-DLC 指示テンプレート集

各 PR セッションでの AI-DLC 操作に使用するプロンプトテンプレートを以下に整理する。

### セッション開始時に投入する Standing Rule

```
Every time you update a document, check whether the change impacts
the requirements document and user stories, and prompt me if it does.
```

### 探索フェーズ（書き換えを伴わない議論）

```
Do not update any documents. [議論したい内容を記述]
```

### 修正指示

```
Please update [対象ファイルパス] to reflect [変更内容].
Then check whether any upstream documents — requirements, user stories,
vision document — also need to be updated.
```

### セッション中断後の再開（state file 経由）

```
Go to aidlc-docs/aidlc-state.md, find the first unchecked item,
then go to the corresponding plan file and resume from that point.
```

### 全 PR マージ後の独立批評（新規セッションで実行）

```
Produce a critique document of the inception artifacts under aidlc-docs/inception/.
Do this in a new context separate from everything else.
Save the output to reports/inception-critique.md, not aidlc-docs/.
```

---

## 進行管理

各トピックの着手・完了状況を以下の表で追跡する。

| トピック | 状態 | PR |
|---|---|---|
| A-1 「両刃のゲーミフィケーション」明文化 | 未着手 | — |
| A-2 計測項目 MECE 化 | 未着手 | — |
| A-3 フリーランス時スコア固定問題の解消 | 未着手 | — |
| B-1 単一 Lambda 構成の根拠明示 | 未着手 | — |
| C-1 README.md 作成 | 未着手 | — |
| C-2 Mermaid 図追加 | 未着手 | — |
| C-3 ドキュメント相互リンク強化 | 未着手 | — |
| D-1 要件整合性問題の一括解消 | 未着手 | — |
| D-2 ニックネーム必須化 | 未着手 | — |
| D-3 Workspace Root パスの正規化 | 未着手 | — |

---

## 本書類審査の改善対象から外した項目（参考）

自己レビュー初版では改善候補として挙げていたが、本ハッカソン公式の評価軸（Intent 明確さ / Unit 分解 / 創造性とテーマ適合性 / ドキュメント品質）および本ハッカソンが「サービスでの AI 使用は必須要件としない」旨を踏まえ、本書類審査向けの改善対象からは外した項目を以下に記録する。これらは予選以降の Construction フェーズで必要に応じて取り組む。

- **AI 活用度の引き上げ**（Bedrock Agent 化、Strands Agents の動的フロー化等）  
  本サービスにおける LLM の役割は「ダメラベル生成」というガチャ的な遊び要素に限定されており、Claude Haiku 4.5 による単発呼び出しで十分との設計判断を維持する。
- **LLM 出力に対するテスト戦略の精緻化**  
  上記の通り遊び要素であるため、本フェーズではプロンプトの動作確認のみとし、LLM-as-judge 等の本格的な評価フレームワーク導入は見送る。
- **コスト見積もり / 観測性（CloudWatch 等）の方針策定**  
  本フェーズの評価軸外であり、Construction フェーズでの実装時に並行して整理する。
- **リスクおよび前提条件の独立セクション化**  
  本フェーズでは Intent / 創造性 / 整合性の改善を優先する。

---

## 参考文献

- [AWS Summit Japan 2026 AI-DLC ハッカソン応募ページ](https://pages.awscloud.com/summit-japan-2026-hackathon-reg.html)
- [aidlc-workflows で Inception を体験しよう（Zenn / AWS Japan）](https://zenn.dev/aws_japan/articles/aidlc-workflows)
- [WORKING-WITH-AIDLC.md（公式運用ガイド）](https://github.com/awslabs/aidlc-workflows/blob/main/docs/WORKING-WITH-AIDLC.md)
