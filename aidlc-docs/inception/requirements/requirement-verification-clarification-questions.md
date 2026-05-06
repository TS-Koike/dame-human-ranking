# Requirements Clarification Questions — ダメ人間ランキング

回答の中に矛盾が検出されました。以下の確認質問に回答してください。

---

## 矛盾 1: ユーザー認証の扱い

**Q2の回答** (「Cognito認証を使用したい」) が、以下の仕様と矛盾しています：
- `inputs/vision.md` MVP スコープ OUT: 「ユーザー認証・アカウント管理」
- `inputs/tech-env.md` セキュリティ方針: 「MVP では認証なし（性善説・自己申告ベース）」

Cognito認証を追加すると、スコープ・アーキテクチャ・コストが大きく変わります。

### Clarification Question 1
ユーザー認証についてどのように扱いますか？

A) 認証ありに方針変更 — Amazon Cognito を使用したユーザー認証をMVPに含める（vision.mdのスコープOUTを上書き）
B) 認証なしを維持 — vision.mdの方針通り認証なしで進める（ランキングはニックネームなどで識別）
X) Other (please describe after [Answer]: tag below)

[Answer]: A

---

### Clarification Question 2
（Clarification Question 1 で A を選択した場合のみ回答してください）
Cognitoの認証方式はどれを使用しますか？

A) メールアドレス + パスワード
B) Googleソーシャルログイン
C) メールアドレス + パスワード + Googleソーシャルログイン（両方対応）
X) Other (please describe after [Answer]: tag below)

[Answer]: A
