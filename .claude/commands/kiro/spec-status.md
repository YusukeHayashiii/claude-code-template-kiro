---
description: 仕様のステータスと進捗を表示する
allowed-tools: Bash, Read, Glob, Write, Edit, MultiEdit, Update
---

# 仕様ステータス (Specification Status)

機能の現在のステータスと進捗を表示: **$ARGUMENTS**

## 仕様コンテキスト (Spec Context)

### 仕様ファイル
- 仕様ディレクトリ: !`ls -la .kiro/specs/$ARGUMENTS/`
- 仕様メタデータ: @.kiro/specs/$ARGUMENTS/spec.json
- 要件: @.kiro/specs/$ARGUMENTS/requirements.md
- 設計: @.kiro/specs/$ARGUMENTS/design.md
- タスク: @.kiro/specs/$ARGUMENTS/tasks.md
 - SOW（詳細）: @.kiro/specs/sow/$ARGUMENTS.md（存在すれば）

### すべての仕様の概要
- 利用可能な仕様: !`ls -la .kiro/specs/`
- アクティブな仕様: !`find .kiro/specs/ -name "spec.json" -exec grep -l "implementation_ready.*true" {} \;`

## タスク: ステータスレポートの生成

spec.json で指定された言語（`@.kiro/specs/$ARGUMENTS/spec.json` の "language" フィールド）で、仕様の包括的なステータスレポートを作成:

### 1. 仕様の概要 (Specification Overview)
表示内容:
- 機能名と説明
- 作成日と最終更新日
- 現在のフェーズ（requirements/design/tasks/implementation）
- 全体の完了率

### 2. フェーズ別ステータス
各フェーズについて表示:
- ✅ **Requirements フェーズ**: [completion %]
  - 要件数: [number]
  - 受け入れ基準の定義: [yes/no]
  - 要件カバレッジ: [complete/partial/missing]

- ✅ **Design フェーズ**: [completion %]
  - アーキテクチャ記述: [yes/no]
  - コンポーネント定義: [yes/no]
  - 図の作成: [yes/no]
  - 統合計画: [yes/no]

- ✅ **Tasks フェーズ**: [completion %]
  - 総タスク数: [number]
  - 完了タスク数: [number]
  - 残タスク数: [number]
  - ブロック中タスク数: [number]

### 3. 実装進捗 (Implementation Progress)
実装フェーズの場合:
- タスク完了の内訳
- 現在のブロッカーや問題
- 完了までの見積り時間
- 次に必要なアクション

#### タスク完了の追跡
- 可能なら SOW（`.kiro/specs/sow/$ARGUMENTS.md`）のチェックボックスを解析
  - `- [x]`（完了） と `- [ ]`（未完了）
  - 完了/総タスク数と完了率を表示
- SOW が無い場合は `tasks.md` を解析（機能レベルの大タスク）
- 次に着手すべき未完了項目を特定

### 4. 品質メトリクス (Quality Metrics)
表示:
- 要件カバレッジ: [percentage]
- 設計の完全性: [percentage]
- タスクの粒度: [適切/大きすぎる/小さすぎる]（`tasks.md` は機能レベル、詳細は SOW）
- 依存関係の解消状況: [yes/no]

### 5. 推奨事項 (Recommendations)
ステータスに基づき提示:
- 次に取るべきステップ
- 対処が必要な潜在的課題
- 改善の提案
- 完了に必要な不足要素

### 6. ステアリング整合性 (Steering Alignment)
ステアリング文書との整合を確認:
- アーキテクチャの一貫性: [aligned/misaligned]
- 技術スタック準拠: [compliant/non-compliant]
- プロダクト要件との整合: [aligned/misaligned]

## 実行手順 (Instructions)

1. **spec.json の言語を確認** - メタデータで指定された言語を使用
2. **全ての仕様ファイルを解析** して現状を把握
3. **各フェーズの完了率を算出**
4. **現在の進捗に基づいて次アクションを特定**
5. **ブロッカーや問題を強調**
6. **前進のための明確な推奨事項を提示**
7. **ステアリング整合性を確認** して一貫性を担保

仕様の進捗と次の一手を明確に可視化するステータスレポートを生成すること。
