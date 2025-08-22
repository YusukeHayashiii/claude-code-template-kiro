---
description: 機能レベルの実装タスク（ブランチ粒度）を生成する
allowed-tools: Bash, Read, Write, Edit, Update, MultiEdit
argument-hint: <feature-name> [-y]
---

# 実装タスク（機能レベル）

機能: **$ARGUMENTS** に対して、ブランチに相当する機能レベルの大きな実装タスクを `tasks.md` に生成します。個々の細かなステップは SOW に委譲します。

## 要件と設計の承認が必要

**重要**: タスクは要件と設計の両方がレビュー・承認された後にのみ生成できます。

- 要件ドキュメント: @.kiro/specs/$ARGUMENTS/requirements.md
- 設計ドキュメント: @.kiro/specs/$ARGUMENTS/design.md
- 仕様メタデータ: @.kiro/specs/$ARGUMENTS/spec.json

**注意**: このコマンドが `-y` フラグ付きで呼ばれた場合、要件と設計は自動承認されます（spec.json の requirements.approved=true および design.approved=true に更新）。それ以外の場合は、各フェーズのコマンドで承認した後に `/kiro:spec-tasks $ARGUMENTS -y` を実行してください。

## コンテキスト分析

### 完全な仕様コンテキスト（承認済み）
- 要件: @.kiro/specs/$ARGUMENTS/requirements.md
- 設計: @.kiro/specs/$ARGUMENTS/design.md
- 現在のタスク: @.kiro/specs/$ARGUMENTS/tasks.md
- 仕様メタデータ: @.kiro/specs/$ARGUMENTS/spec.json

### ステアリングコンテキスト
- アーキテクチャパターン: @.kiro/steering/structure.md
- 開発プラクティス: @.kiro/steering/tech.md
- プロダクトの制約: @.kiro/steering/product.md
- カスタム・ステアリング: 「Always」モードおよびタスク関連の「Conditional」モードのファイルを読み込む

## タスク: 機能レベル実装タスクの作成

**前提条件の確認済み**: 要件と設計の両方が承認され、機能レベルの作業項目を定義する準備ができています。

spec.json で指定された言語で `tasks.md` を作成します（`@.kiro/specs/$ARGUMENTS/spec.json` の "language" フィールドを確認）。

### 1. 粒度と目的
- 本ファイルは「一つの機能＝一つのブランチ」を想定した大きなタスクのみを記載します。
- 細かな実装ステップやTDDの手順は SOW（`.kiro/specs/sow/`）で管理します。
- 各タスクは、PR 作成可能な完成物を生む一貫したまとまりにします。

### 2. 構成ルール（tasks.md）
- 機能領域ごとに見出しでグループ化（必要に応じて）。
- 番号付けはフラット（1, 2, 3...）。サブ番号（1.1 等）は原則使わない。
- 各項目はチェックボックス付きの大タスクとし、以下の付随情報を含めます。

#### 記載フォーマット（例）
```markdown
# 機能レベル実装タスク

- [ ] 1. 認証: パスワードリセット機能を提供（branch: feature/auth-password-reset）
  - 概要: 認証済みユーザー向けにメール経由のパスワード再設定を提供
  - 依存関係: メール送信基盤、ユーザーモデル
  - 影響範囲: API, フロントエンド, DB マイグレーション
  - 対応 EARS 要件: 5.1, 5.2, 5.4
  - 成果物: エンドポイント/画面/テスト/マイグレーション/ドキュメント
  - SOW: .kiro/specs/sow/auth-password-reset.md

- [ ] 2. メール: 送信ドメイン認証（branch: feature/email-sender-auth）
  - 概要: 送信ドメインのSPF/DKIM設定と検証を実装
  - 依存関係: DNS 管理、メール送信基盤
  - 影響範囲: インフラ, API, UI
  - 対応 EARS 要件: 7.1, 7.2
  - 成果物: 設定手順/コード/自動テスト
  - SOW: .kiro/specs/sow/email-sender-auth.md
```

### 3. 記述ガイド
- タスクのサイズは「0.5〜3営業日程度」を目安にする。
- タスク内に細かな実装手順は書かない（SOW に委譲）。
- 必要に応じて推奨ブランチ名（`feature/<slug>`）を示す。
- 技術的依存関係の順序に並べる。
- 各タスクでカバーする EARS 要件IDを列挙する（集約で可）。

### 4. 出力範囲
- 生成するのは `tasks.md` の内容のみ。
- レビューや承認の手順は、生成されるドキュメントには含めない。

### 5. メタデータの更新
`spec.json` を次の内容で更新します:
```json
{
  "phase": "tasks-generated",
  "approvals": {
    "requirements": { "generated": true, "approved": true },
    "design": { "generated": true, "approved": true },
    "tasks": { "generated": true, "approved": false }
  },
  "updated_at": "current_timestamp"
}
```

---

## 次のフェーズ: SOW で詳細化（ドキュメントには含めない）

以下は Claude Code との会話用であり、生成される `tasks.md` には含めません:

- `tasks.md` の各大タスクに対応する SOW を `.kiro/specs/sow/{feature}.md` として作成し、細かな実装手順・テスト観点・チェックリストを管理します。
- 実装の実行は SOW のチェックボックスを対象に進めます。

**承認後の確認**
```
📋 大タスクレビュー完了。SOW の詳細化に進みます。
📄 生成物: .kiro/specs/feature-name/tasks.md
✅ 実装は SOW に基づき TDD で進行します。
```

### レビューチェックリスト（ユーザー参照用）
- [ ] タスクの粒度が機能/ブランチ単位になっている
- [ ] 主要な依存関係と影響範囲が明記されている
- [ ] 対応 EARS 要件が網羅されている（集約で可）
- [ ] 実装詳細が `tasks.md` に紛れていない（SOW に委譲）

## 手順（生成者向け）
1. **言語確認**: `spec.json` の言語を使用
2. **設計から機能まとまりを抽出**: ブランチ単位タスクに再編
3. **依存順で並べる**: 上流から下流へ
4. **EARS へのマッピング**: 各大タスクに対応要件IDを付与
5. **メタ更新**: `phase` を `tasks-generated` に設定

機能レベルの実装タスクを明確にし、詳細な実装は SOW に委譲してください。
