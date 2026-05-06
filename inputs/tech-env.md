# 技術環境 — ダメ人間ランキング

## 言語・パッケージ管理
| 項目 | 選択 |
|---|---|
| 言語 | Python 3.12 |
| パッケージ管理 | uv |
| 仮想環境 | uv 管理 |

## フレームワーク・ライブラリ
| 用途 | 採用 | 備考 |
|---|---|---|
| LLM 接続 | Amazon Bedrock（Claude Sonnet 4.5 / 4.6） | リージョン: ap-northeast-1 想定 |
| エージェントフレームワーク | Strands Agents | スコア計算・ラベル生成に活用 |
| Web フレームワーク | FastAPI | バックエンド API |
| フロントエンド | Next.js (TypeScript) | UI・ランキング表示・X 共有 |
| テスト | pytest + pytest-asyncio | |
| 静的解析 | ruff, mypy | |

## クラウドサービス（許可リスト）
| サービス | 用途 |
|---|---|
| Amazon Bedrock | LLM 推論（ダメラベル生成・スコアコメント生成） |
| AWS Lambda | API・スコア計算処理の実行環境 |
| Amazon DynamoDB | ユーザーのダメ要素データ・ランキングデータ保存 |
| Amazon S3 | 共有用画像の一時保存 |
| Amazon API Gateway | フロントエンドからのリクエスト受け口 |

## クラウドサービス（禁止リスト）
| 禁止 | 理由 | 代替 |
|---|---|---|
| OpenAI / Anthropic 直接 API | Bedrock 縛り | Bedrock 経由の Claude |
| 長期稼働する EC2 | 運用負荷とコスト | Lambda |
| RDS | オーバースペック | DynamoDB |

## アーキテクチャ・パターン
- API スタイル: REST（FastAPI + API Gateway）
- データパターン: カテゴリごとに 100 点満点でスコア計算、複数ユーザー間で比較するランキング構造
- プロジェクト構成: モノレポ、`backend/` と `frontend/` でディレクトリ分割
- ディレクトリ案: `backend/api/`, `backend/scoring/`, `backend/ranking/`, `frontend/`
- スコアリング: カテゴリごとに 100 点、継続ダメ行動に対する重み付けボーナスあり
- ダメラベル: スコア帯ごとに LLM が面白いラベルを生成（例: 0点→二宮金次郎、70点→こたつの賢者、100点→悟りを開いたもの）

## セキュリティ
| 項目 | 方針 |
|---|---|
| 認証 | MVP では認証なし（性善説・自己申告ベース） |
| 暗号化 | DynamoDB / S3 とも at rest 暗号化、転送時は TLS |
| シークレット管理 | AWS Secrets Manager、リポジトリには絶対置かない |
| 入力検証 | 数値・文字列の範囲チェック（不正値の排除） |

## テスト
| テスト種別 | 方針 |
|---|---|
| ユニットテスト | スコア計算ロジック、ラベル生成ロジック |
| 統合テスト | API エンドポイント → DynamoDB のデータフロー |
| カバレッジ目標 | 80% 以上 |
| CI ゲート | ruff + mypy + pytest が全て通過 |

## X（旧 Twitter）連携
- ランキング結果をテキストまたは OGP 画像として生成し、X の Share URL（`https://twitter.com/intent/tweet`）で共有
- 画像生成は S3 に一時保存してリンク共有
