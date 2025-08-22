---
description: 仕様のための技術設計を作成する
allowed-tools: Bash, Glob, Grep, LS, Read, Write, Edit, MultiEdit, Update, WebSearch, WebFetch
argument-hint: <feature-name> [-y]
---

# 技術設計 (Technical Design)

機能に対する包括的な技術設計を作成する: **$ARGUMENTS**

## 要件承認が必須

**重要**: 設計は、要件がレビュー・承認された後にのみ生成できる。

- 要件ドキュメント: @.kiro/specs/$ARGUMENTS/requirements.md
- 仕様メタデータ: @.kiro/specs/$ARGUMENTS/spec.json

**注記**: このコマンドを `-y` フラグ付きで呼び出した場合、要件は自動承認される（spec.json の requirements.approved=true に更新）。そうでない場合は、先に `/kiro:spec-requirements $ARGUMENTS` を実行し、レビュー承認後に `/kiro:spec-design $ARGUMENTS -y` を実行すること。

## コンテキスト分析

### 要件の基盤
**重要**: 設計は承認済みの要件ドキュメントに基づいて構築すること。

- **要件ドキュメント**: @.kiro/specs/$ARGUMENTS/requirements.md
- **EARS 形式の要件**: 各要件に受け入れ基準が付随
- **ユーザーストーリー対応付け**: 設計コンポーネントは特定のユーザーストーリーに対応すること
- **制約と受け入れ基準**: 技術判断に反映させること

**検証必須**: 続行前に requirements.md の存在と承認を確認すること。

### ステアリング文脈
- 現行アーキテクチャ: @.kiro/steering/structure.md
- 技術スタック: @.kiro/steering/tech.md
- プロダクト制約: @.kiro/steering/product.md
- カスタムステアリング: 「Always」モードおよびデザインパターンに一致する「Conditional」モードのファイルを読み込む

### 現在の仕様コンテキスト
- 現在の設計: @.kiro/specs/$ARGUMENTS/design.md
- 仕様メタデータ: @.kiro/specs/$ARGUMENTS/spec.json

## タスク: 技術設計を作成する

**前提条件の確認済み**: 要件は承認され、設計フェーズに進む準備が整っている。

### 調査・リサーチプロセス

**必須**: 設計プロセス中に調査・リサーチを実施すること。

1. **技術リサーチ**
   - 技術スタックに関する最新のベストプラクティスを調査
   - セキュリティ考慮事項と最新標準を確認
   - パフォーマンス指標とスケーリング手法をレビュー
   - 既存アーキテクチャとの統合パターンを検討

2. **コンテキスト構築**
   - 会話スレッド内にリサーチの文脈を蓄積
   - 設計判断に影響する主要な知見を記録
   - 参照元を明記し、関連リンクを付与
   - アーキテクチャ選定に影響する示唆を要約

3. **要件分析**
   - 各設計コンポーネントを特定の EARS 要件にマッピング
   - すべてのユーザーストーリーが技術設計で扱われていることを確認
   - 受け入れ基準を提案ソリューションで満たせることを検証
   - 要件と技術的実現性のギャップを特定

### 設計ドキュメントの生成

リサーチ結果を取り込みつつ、spec.json で指定された言語で包括的な設計ドキュメントを生成する:

### 1. 設計ドキュメント構成
spec.json の言語設定に従い design.md を生成（`@.kiro/specs/$ARGUMENTS/spec.json` の "language" フィールドを参照）:

```markdown
# Technical Design

## Overview
[要件 requirements.md の要点を参照しつつ、実装アプローチの技術的概要]

## Requirements Mapping

### Design Component Traceability
各設計コンポーネントは特定要件に対応:
- **[Component 1]** → X.X: [EARS 要件の参照]
- **[Component 2]** → Y.Y: [EARS 要件の参照]
- **[Integration Layer]** → Z.Z: [EARS 要件の参照]

### User Story Coverage
[requirements.md のすべてのユーザーストーリーがカバーされていることを確認]
- User Story 1: [このストーリーを設計でどう扱うか]
- User Story 2: [このストーリーに対する技術アプローチ]

## Architecture

```mermaid
graph TB
    A[Frontend Layer] --> B[API Gateway]
    B --> C[Business Logic]
    C --> D[Data Layer]
    D --> E[Database]
```

### Technology Stack
[リサーチ結果と要件分析に基づく]

- **Frontend**: [React/Vue/Next.js] + [TypeScript]
- **Backend**: [FastAPI/Express/Django] + [Language]
- **Database**: [PostgreSQL/MySQL/MongoDB]
- **Authentication**: [JWT/OAuth/Auth0]
- **Testing**: [Jest/pytest] + [Testing Library/Playwright]
- **Deployment**: [Docker/Vercel/AWS/GCP]

### Architecture Decision Rationale
[主要技術選定の理由をリサーチに基づき記述]

- **なぜ [Frontend Framework] か**: [リサーチに基づく根拠]
- **なぜ [Backend Technology] か**: [性能・拡張性・チーム熟達度の観点]
- **なぜ [Database Choice] か**: [データモデル要件・一貫性・スケールパターン]
- **なぜ [Authentication Method] か**: [セキュリティ要件・統合性・UX]

### 画面遷移（該当する場合）
[主要なナビゲーションと状態遷移を図で表現]

### データフロー
[システム内を流れるデータの流れを記述]

#### 主要ユーザーフロー
最重要 1〜3 フローに対するシーケンス図を含める:

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant API
    participant DB
    
    User->>Frontend: action
    Frontend->>API: request
    API->>DB: query
    DB-->>API: result
    API-->>Frontend: response
    Frontend-->>User: update UI
```

## コンポーネントとインターフェース
包括的なコンポーネント分解を作成。

### バックエンドサービスとメソッドシグネチャ
要件で特定された各サービスについて、公開メソッドを簡潔なドックストリング付きで列挙。例（Python）:
```python
class InvoiceService:
    def create_invoice(self, data: InvoiceData) -> Invoice:  # create & persist
    def send_invoice(self, invoice_id: str) -> None          # email/send
```

### フロントエンドコンポーネント
表形式で提供: コンポーネント名 │ 責務 │ Props/State の概要。

### API エンドポイント
詳細な API エンドポイント一覧:

| Method | Route | Purpose | Auth | Status Codes |
|--------|-------|---------|------|--------------|
| GET    | /api/[resource] | 一覧取得 | Required | 200, 401, 500 |
| POST   | /api/[resource] | 作成 | Required | 201, 400, 401, 500 |
| PUT    | /api/[resource]/:id | 更新 | Required | 200, 400, 401, 404, 500 |
| DELETE | /api/[resource]/:id | 削除 | Required | 204, 401, 404, 500 |

## データモデル

### ドメインエンティティ
1. **[Entity1]**: [簡潔な説明]
2. **[Entity2]**: [簡潔な説明]
3. **[Entity3]**: [簡潔な説明]

### エンティティ関係
```mermaid
erDiagram
    USER ||--o{ PROJECT : "owns"
    PROJECT ||--|{ TASK : "contains"
    USER ||--o{ TASK : "creates"
```

### データモデル定義
言語別モデル（TypeScript の interface や Python の dataclass）を提示:

```typescript
interface [ModelName] {
  id: string;
  // 要件に基づき関連フィールドを追加
  createdAt: Date;
  updatedAt: Date;
}
```

```python
@dataclass
class [ModelName]:
    id: str
    # 要件に基づき関連フィールドを追加
    created_at: datetime
    updated_at: datetime
```

### データベーススキーマ
[SQL スキーマ or NoSQL ドキュメント構造]

リレーショナル（SQL）DB を用いる場合、開始点となる最小スキーマ例:

```sql
CREATE TABLE users (
  id VARCHAR(36) PRIMARY KEY,
  email VARCHAR(255) NOT NULL UNIQUE,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP NULL
);

CREATE INDEX idx_users_created_at ON users (created_at);
```

- 必要に応じて外部キーや追加の制約/インデックスを追加。

### マイグレーション戦略（該当する場合）
- スキーマ変更に対する移行アプローチ
- 後方互換性の考慮
- データ変換要件
- パフォーマンスのためのインデックス戦略

## エラーハンドリング
[包括的なエラーハンドリング戦略]

## セキュリティ考慮（該当する場合）
[セキュリティ考慮を簡潔に]
- 役割ベース認可を伴う JWT 認証、入力バリデーション
- 速度制限、CORS、データ暗号化など OWASP プラクティスを適用

## パフォーマンスとスケーラビリティ（該当する場合）

### パフォーマンス目標
| Metric | Target | Measurement |
|--------|--------|-------------|
| Response Time (p95) | < 200ms | API endpoints |
| Response Time (p99) | < 500ms | API endpoints |
| Throughput | > 1000 req/sec | Load testing |
| Database Query (p99) | < 50ms | Query monitoring |
| Concurrent Users | > 10,000 | System capacity |

### キャッシュ戦略
- **ブラウザキャッシュ**: 静的アセット、API レスポンス
- **CDN**: メディアファイル、静的コンテンツ
- **アプリケーションキャッシュ**: セッションデータ向けに Redis/Memcached
- **データベースキャッシュ**: クエリ結果のキャッシュ

### スケーラビリティアプローチ
- アプリケーションサーバの水平スケール
- データベースのリードレプリカ
- 非同期処理のためのバックグラウンドジョブキュー
- 負荷指標に基づくオートスケーリング

## テスト戦略

- 目的/スコープ: [品質リスク低減 / 回帰防止 / 客観的受け入れ]
- 使用方法: 該当行のみ残し、不要な行は削除（N/A としない）

### リスクマトリクス
| Area | Risk | Must | Optional | Ref |
|---|---|---|---|---|
| AuthN/Z | [H/M/L] | Unit, Contract, E2E | Security | [X.X] |
| External API | [H/M/L] | Contract, Integration | Resilience | [X.X] |
| Data Integrity | [H/M/L] | Unit, Property | Integration | [X.X] |
| Critical UX Flows | [H/M/L] | E2E (≤3) | A11y | [X.X] |
| Performance | [H/M/L] | Perf smoke | Load/Stress | [SLO/Perf table] |

### レイヤ別ミニマム
- Unit: コアビジネスロジックの境界/例外ケース
- Contract (API): provider/consumer 契約の固定
- Integration: DB/外部依存の統合
- E2E (≤3): 主要ユーザーフロー（正常系 + エッジ）

### CI ゲート
| Stage | Run | Gate | SLA |
|---|---|---|---|
| PR | Unit + Contract | Fail = block | ≤Xm |
| Staging | Integration + E2E | Fail = block | ≤Ym |
| Nightly (if) | Performance/Resilience | Regression → issue | - |

### Exit 条件
- Sev1/Sev2 = 0
- すべてのゲートを通過
- 非機能目標を満たす（例外は記録された承認が必要）

```

### 2. ドキュメント生成
生成するのは設計ドキュメント本体のみ。レビューや承認の手順は実際のドキュメントファイルに含めないこと。

### 3. メタデータ更新
spec.json を次の内容で更新:
```json
{
  "phase": "design-generated",
  "approvals": {
    "requirements": {
      "generated": true,
      "approved": true
    },
    "design": {
      "generated": true,
      "approved": false
    }
  },
  "updated_at": "current_timestamp"
}
```

---

## 対話的承認（ドキュメントには含めない）

以下は Claude Code の会話用であり、生成されるドキュメントには含めない:

### 対話的承認プロセス
## 次フェーズ: インタラクティブ承認

design.md を生成後、設計をレビューし次を選択:

**設計が良好な場合:**
`/kiro:spec-tasks $ARGUMENTS -y` を実行してタスクフェーズへ進む

**設計に修正が必要な場合:**
修正点を依頼し、修正後に本コマンドを再実行

`-y` フラグは設計を自動承認し、タスクを直接生成する。これによりレビューの厳格さを保ちつつワークフローを効率化する。

### レビュー用チェックリスト（参考）
- [ ] 技術設計が包括的で明瞭
- [ ] 既存システムのアーキテクチャと整合
- [ ] 技術選定が適切
- [ ] コンポーネントとインターフェースが明確
- [ ] データモデルが適切
- [ ] エラーハンドリングが適切
- [ ] テスト戦略が適切

## 実行手順

1. **要件の基盤を検証** - requirements.md の存在と承認を確認
2. **spec.json の言語を確認** - メタデータで指定された言語を使用
3. **包括的なリサーチを実施**:
   - 技術のベストプラクティスと最新標準を調査
   - セキュリティ、性能、統合の観点を検討
   - 会話スレッドにリサーチ知見を蓄積
   - 設計判断に影響する情報源と要点を記録
4. **要件を精査**:
   - 各設計コンポーネントを具体的な EARS 要件に対応付け
   - すべてのユーザーストーリーを技術設計でカバー
   - 受け入れ基準が満たせることを検証
5. **ステアリングのパターンに従う**（既存方針の踏襲）
6. **論理的構成で文書化**:
   - Overview → Research/Context → Requirements Mapping → Architecture（必要なら画面遷移・データフロー）→ Components → Data Models → Error Handling → Security → Performance → Testing
7. **詳細なコンポーネント設計** を作成（明確なインターフェースと API 仕様）
8. **包括的なダイアグラム** を mermaid で作成（アーキ、画面遷移、データフロー、ER 図）
9. **設計の根拠** を明記（主要な技術判断の理由）
10. **具体的な性能目標** とテスト戦略を定義
11. **トラッキングメタデータ** を完了時に更新

スケーラビリティ、セキュリティ、保守性を適切に考慮し、徹底したリサーチと明示的な要件トレーサビリティに基づく、実装フェーズの明確な青写真となる設計を生成すること。
think deeply
