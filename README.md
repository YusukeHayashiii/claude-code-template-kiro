# Claude Code Kiro スタイル仕様駆動テンプレート

このリポジトリは、Claude Code のコマンド（.claude/commands）で回す「Kiro スタイルの仕様駆動開発（Spec-Driven Development）」のテンプレートです。要件→設計→タスク→実装を一貫したドキュメントとコマンドで進めます。

---

## ディレクトリ構成

```text
.kiro/
  ├─ specs/
  │   ├─ requirements.md      # 要件（EARS 準拠）
  │   ├─ design.md            # 設計
  │   ├─ tasks.md             # 開発全体で必要なタスク（機能全体の計画）
  │   ├─ spec.json            # メタデータ/承認状態
  │   ├─ sow/                 # 各ブランチ実装のSOW（詳細タスク: 実装手順/チェック）
  │   │   └─ <n>_<feature>.md or <feature>.<branch>.md
  │   └─ dev_log/             # 実装ログ（PR 前後のまとめ、任意）
  └─ steering/                # プロダクト/技術/構造のステアリング
      ├─ product.md
      ├─ tech.md
      ├─ structure.md
      ├─ branch_rule.md       # ブランチ命名規則
      └─ logging.md           # ロギングポリシー

.claude/commands/kiro/        # Claude Code で使うコマンド定義
  ├─ spec-init.md
  ├─ spec-requirements.md
  ├─ spec-design.md
  ├─ spec-tasks.md
  ├─ sow.md
  ├─ spec-status.md
  ├─ spec-impl.md
  └─ steering.md

CLAUDE.md                      # 運用の補足（SOW・ブランチ命名など）
README.md                      # このテンプレートの説明
```

---

## コマンド（Claude Code のスラッシュコマンド）

> Claude Code のチャット欄で実行します。例: `/kiro:spec-init 認証機能を追加`
> 実務では最初に `/kiro:steering` を実行して、プロジェクトコンテキストを AI に読み込ませてください。

### /kiro:spec-init
機能ディレクトリを初期化します。
- 生成物: `.kiro/specs/{requirements.md, design.md, tasks.md, spec.json}`

### /kiro:spec-requirements <feature>
要件（EARS 準拠）を生成し、レビューして承認します。

### /kiro:spec-design <feature>
承認済み要件をもとに設計を生成し、レビューして承認します。

### /kiro:spec-tasks <feature> [-y]
設計から「当該機能の開発全体」で必要なタスクを `tasks.md` に列挙します。
- 粒度: 機能全体の計画（ブランチ実装の具体ステップは含めない）
- ブランチ実装の具体ステップは SOW（`.kiro/specs/sow/`）で管理
- `-y` で設計/要件の自動承認も可能（`spec.json` を更新）

### /kiro:sow <feature> [--title "..."] [--branch <name>]
各ブランチ実装の SOW（Statement of Work）を作成/更新します。
- 既定: `.kiro/specs/sow/<n>_<feature>.md` を採番して新規作成
- あるいは `<feature>.<branch>.md` 形式で保存（ブランチ名を明示する場合）
- テンプレ: 目的/範囲/依存関係/影響範囲/EARSマッピング/チェックリスト/TDD/DoD/リスク/ロールバック

### /kiro:spec-status <feature>
仕様の進捗を可視化します。
- SOW があれば SOW のチェックボックスを解析（詳細進捗）
- 無ければ `tasks.md` を解析（機能全体の進捗）

### /kiro:spec-impl <feature> <task-numbers>
TDD で実装タスクを進めます。
- 実行対象は SOW を優先（`.kiro/specs/sow/` のチェックボックス）
- SOW が無ければ `tasks.md` の該当項目を対象に実行
- 完了時にチェックボックスを `[x]` に更新します

---

## タスク運用ポリシー

- `tasks.md`（機能全体の計画）
  - 当該機能の開発全体を通して必要なタスクを列挙
  - 例: 概要 / 依存関係 / 影響範囲 / 対応 EARS 要件（集約） / SOW リンク
- `sow/<n>_<feature>.md` または `sow/<feature>.<branch>.md`（ブランチ実装の詳細）
  - 各ブランチ実装ごとの手順・テスト観点・チェックリストを管理
  - `/kiro:sow` で作成し、`/kiro:spec-impl` は SOW のチェックボックスを対象に TDD 実行

- プルリクエスト前に、実装内容を `.kiro/specs/dev_log/` に要約して保存する
- ブランチ名の基本形は `feature/<n>_<feature>`（詳細は `.kiro/steering/branch_rule.md` を参照）
- プルリクエスト作成前に、`requirements.md` / `design.md` / `tasks.md` / `SOW` / `spec.json` を最新化する
- PR は `gh pr create` で作成可能（Claude Code からの自動作成も可）
- 開発を中断する場合は、`.kiro/specs/next_action.md` に再開時のネクストアクションを明記する
- 重要な変更後は、`/kiro:steering` を再実行してステアリングを最新化する

---

## クイックスタート

> 実務では最初に `/kiro:steering` を実行して、プロジェクトコンテキストを AI に読み込ませてください。

1. 仕様を初期化
```text
/kiro:spec-init 認証システムのパスワードリセット機能を追加する
```
2. 要件を作成・承認
```text
/kiro:spec-requirements auth-password-reset
```
3. 設計を作成・承認
```text
/kiro:spec-design auth-password-reset
```
4. 機能全体のタスクを生成
```text
/kiro:spec-tasks auth-password-reset
```
5. 各ブランチ実装の SOW を作成
```text
/kiro:sow auth-password-reset --title "パスワードリセット（メール経由）" --branch feature/auth-reset-email
```
6. 実装を TDD で進める
```text
/kiro:spec-impl auth-password-reset 1,2,3
```
7. 進捗を確認
```text
/kiro:spec-status auth-password-reset
```

---

## SOW テンプレ例

```
# SOW: [1] auth-password-reset

ブランチ: feature/1_auth-password-reset
タイトル: パスワードリセット（メール経由）

## 概要
- 目的:
- 範囲:
- 期待する成果物:

## 依存関係と影響範囲
- 依存関係: 
- 影響範囲: [API / FE / DB Migration など]

## 対応 EARS 要件
- 5.1, 5.2, 5.4

## 実装チェックリスト（TDD）
- [ ] 1. RED: 失敗するテストを追加
- [ ] 2. GREEN: 最小実装でテストを通す
- [ ] 3. REFACTOR: 構造を整える

## 詳細タスク
- [ ] DB: 
- [ ] API: 
- [ ] UI: 
- [ ] TEST: 

## 受け入れ条件（DoD）
- [ ] 主要フローの自動テストが緑
- [ ] 回帰がない（既存テストも緑）
- [ ] ドキュメント更新済み（requirements/design/tasks/SOW/spec.json）

## リスクとロールバック
- リスク: 
- ロールバック手順:
```

---

## 参考
- 本リポジトリのコマンド定義: `.claude/commands/kiro/`
- 運用ルール（特にブランチ命名とSOW作成手順）: `CLAUDE.md` の「フェーズ2: 開発実装」
