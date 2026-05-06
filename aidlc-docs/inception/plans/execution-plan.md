# Execution Plan — ダメ人間ランキング

## Detailed Analysis Summary

### Change Impact Assessment
- **User-facing changes**: Yes — 全機能が新規（入力フォーム・ランキング・スコア・共有）
- **Structural changes**: Yes — モノレポ構成（backend/ + frontend/）の新規構築
- **Data model changes**: Yes — DynamoDB スキーマ設計（ユーザー入力・ランキングデータ）
- **API changes**: Yes — 全 REST API エンドポイントが新規
- **NFR impact**: Yes — 認証（Cognito）・偏差値計算（全ユーザー参照）・LLM統合（Bedrock）

### Risk Assessment
- **Risk Level**: High
- **Rollback Complexity**: Moderate（Greenfield なのでロールバックは容易、ただし AWS リソース削除が必要）
- **Testing Complexity**: Complex（スコア計算ロジック・LLM統合・偏差値計算・Cognito認証フローを包括的にテスト）

---

## Workflow Visualization

```mermaid
flowchart TD
    Start(["User Request"])

    subgraph INCEPTION["🔵 INCEPTION PHASE"]
        WD["Workspace Detection\nCOMPLETED"]
        RE["Reverse Engineering\nSKIPPED"]
        RA["Requirements Analysis\nCOMPLETED"]
        US["User Stories\nEXECUTE"]
        WP["Workflow Planning\nIN PROGRESS"]
        AD["Application Design\nEXECUTE"]
        UG["Units Generation\nEXECUTE"]
    end

    subgraph CONSTRUCTION["🟢 CONSTRUCTION PHASE"]
        FD["Functional Design\nEXECUTE"]
        NFRA["NFR Requirements\nEXECUTE"]
        NFRD["NFR Design\nEXECUTE"]
        ID["Infrastructure Design\nEXECUTE"]
        CG["Code Generation\nEXECUTE"]
        BT["Build and Test\nEXECUTE"]
    end

    subgraph OPERATIONS["🟡 OPERATIONS PHASE"]
        OPS["Operations\nPLACEHOLDER"]
    end

    Start --> WD
    WD -.-> RE
    WD --> RA
    RA --> US
    US --> WP
    WP --> AD
    AD --> UG
    UG --> FD
    FD --> NFRA
    NFRA --> NFRD
    NFRD --> ID
    ID --> CG
    CG --> BT
    BT -.-> OPS
    BT --> End(["Complete"])

    style WD fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style RE fill:#BDBDBD,stroke:#424242,stroke-width:2px,stroke-dasharray:5 5,color:#000
    style RA fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style US fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray:5 5,color:#000
    style WP fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style AD fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray:5 5,color:#000
    style UG fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray:5 5,color:#000
    style FD fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray:5 5,color:#000
    style NFRA fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray:5 5,color:#000
    style NFRD fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray:5 5,color:#000
    style ID fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray:5 5,color:#000
    style CG fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style BT fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style OPS fill:#BDBDBD,stroke:#424242,stroke-width:2px,stroke-dasharray:5 5,color:#000
    style Start fill:#CE93D8,stroke:#6A1B9A,stroke-width:3px,color:#000
    style End fill:#CE93D8,stroke:#6A1B9A,stroke-width:3px,color:#000
    style INCEPTION fill:#BBDEFB,stroke:#1565C0,stroke-width:3px,color:#000
    style CONSTRUCTION fill:#C8E6C9,stroke:#2E7D32,stroke-width:3px,color:#000
    style OPERATIONS fill:#FFF59D,stroke:#F57F17,stroke-width:3px,color:#000

    linkStyle default stroke:#333,stroke-width:2px
```

### Text Alternative (Workflow)

```
INCEPTION PHASE:
  [COMPLETED] Workspace Detection
  [SKIPPED]   Reverse Engineering (Greenfield)
  [COMPLETED] Requirements Analysis
  [EXECUTE]   User Stories
  [CURRENT]   Workflow Planning
  [EXECUTE]   Application Design
  [EXECUTE]   Units Generation

CONSTRUCTION PHASE (future session):
  [EXECUTE]   Functional Design (per-unit)
  [EXECUTE]   NFR Requirements (per-unit)
  [EXECUTE]   NFR Design (per-unit)
  [EXECUTE]   Infrastructure Design (per-unit)
  [EXECUTE]   Code Generation (per-unit, ALWAYS)
  [EXECUTE]   Build and Test (ALWAYS)

OPERATIONS PHASE:
  [PLACEHOLDER] Operations
```

---

## Phases to Execute

### 🔵 INCEPTION PHASE
- [x] Workspace Detection — COMPLETED
- [x] Reverse Engineering — SKIPPED（Greenfield プロジェクト）
- [x] Requirements Analysis — COMPLETED
- [ ] User Stories — **EXECUTE**
  - **Rationale**: 新規ユーザー向け全機能・3ペルソナ定義済み（vision.md）・複雑なビジネスロジック（スコアリング・ランキング・LLM）→ High Priority
- [x] Workflow Planning — IN PROGRESS（本ドキュメント）
- [ ] Application Design — **EXECUTE**
  - **Rationale**: 新コンポーネント多数（API・スコアリング・ランキング・Cognito認証・Bedrock LLM）、サービスレイヤー設計が必要
- [ ] Units Generation — **EXECUTE**
  - **Rationale**: モノレポで複数パッケージ（backend/api, backend/scoring, backend/ranking, frontend）、複雑なスコア計算・偏差値ロジック

### 🟢 CONSTRUCTION PHASE（本セッションのスコープ外）
- [ ] Functional Design — EXECUTE（per-unit）
  - **Rationale**: 偏差値スコア計算・継続性ボーナス・DynamoDB スキーマなど詳細設計が必要
- [ ] NFR Requirements — EXECUTE（per-unit）
  - **Rationale**: Lambda コールドスタート・DynamoDB キャパシティ・Bedrock レイテンシ要件
- [ ] NFR Design — EXECUTE（per-unit）
  - **Rationale**: NFR Requirements 実行を前提
- [ ] Infrastructure Design — EXECUTE（per-unit）
  - **Rationale**: Cognito User Pool・DynamoDB テーブル・Lambda 関数・API Gateway のリソース定義
- [ ] Code Generation — EXECUTE（ALWAYS）
- [ ] Build and Test — EXECUTE（ALWAYS）

### 🟡 OPERATIONS PHASE
- [ ] Operations — PLACEHOLDER

---

## Estimated Timeline

| フェーズ | ステージ | 推定所要 |
|---|---|---|
| INCEPTION | User Stories | 1セッション |
| INCEPTION | Application Design | 1セッション |
| INCEPTION | Units Generation | 1セッション |
| CONSTRUCTION | Functional Design × ユニット数 | 複数セッション |
| CONSTRUCTION | Code Generation × ユニット数 | 複数セッション |
| CONSTRUCTION | Build and Test | 1セッション |

---

## Success Criteria

- **Primary Goal**: ダメ人間ランキングアプリの Inception フェーズ完了（User Stories・Application Design・Units Generation）
- **Key Deliverables**:
  - `aidlc-docs/inception/user-stories/stories.md` (ユーザーストーリー)
  - `aidlc-docs/inception/user-stories/personas.md` (ペルソナ)
  - `aidlc-docs/inception/application-design/` (コンポーネント設計)
  - `aidlc-docs/inception/units/` (作業ユニット分割)
- **Quality Gates**:
  - 全要件がユーザーストーリーにトレースできること
  - コンポーネント間の依存関係が明確であること
  - 各ユニットが独立して実装可能であること
