---
description: 詳細なプロジェクト記述と要件から新しい仕様を初期化する
allowed-tools: Bash, Read, Write, Glob
model: claude-sonnet-4-20250514
---

# 仕様の初期化 (Spec Initialization)

提供されたプロジェクト記述に基づいて新しい仕様を初期化します:

**Project Description**: $ARGUMENTS

## タスク: 仕様構成の初期化

**SCOPE**: このコマンドは、提供された詳細なプロジェクト記述に基づいてディレクトリ構成とメタデータを初期化します。

### 1. 機能名の生成
プロジェクト記述（$ARGUMENTS）から簡潔で説明的な機能名を生成します。  
**既存の `.kiro/specs/` ディレクトリを確認し、生成された機能名が一意であることを確認します。重複する場合は数字サフィックスを付与します（例: feature-name-2）。**

### 2. 仕様ディレクトリの作成
テンプレートファイル付きで `.kiro/specs/{generated-feature-name}/` ディレクトリを作成します:
- `requirements.md` - ユーザーストーリー用の空テンプレート
- `design.md` - 技術設計用の空テンプレート  
- `tasks.md` - 実装タスク用の空テンプレート
- `spec.json` - メタデータと承認トラッキング

### 3. spec.json メタデータの初期化
承認トラッキング付きの初期メタデータを作成します:
```json
{
  "feature_name": "{generated-feature-name}",
  "created_at": "current_timestamp",
  "updated_at": "current_timestamp",
  "language": "ja",
  "phase": "initialized",
  "approvals": {
    "requirements": {
      "generated": false,
      "approved": false
    },
    "design": {
      "generated": false,
      "approved": false
    },
    "tasks": {
      "generated": false,
      "approved": false
    }
  },
  "ready_for_implementation": false
}
```

### 4. プロジェクト文脈付きテンプレートファイルの作成

#### requirements.md（テンプレート）
```markdown
# Requirements Document

## Overview
<!-- Project overview will be generated in /kiro:spec-requirements phase -->

## Project Description (User Input)
$ARGUMENTS

## Requirements
<!-- Detailed user stories will be generated in /kiro:spec-requirements phase -->

```

#### design.md（空テンプレート）
```markdown
# Design Document

## Overview
<!-- Technical design will be generated after requirements approval -->

```

#### tasks.md（空テンプレート｜機能レベル）
```markdown
# 機能レベル実装タスク

<!-- 設計承認後に、機能/ブランチ粒度の大タスクをここに生成します -->
<!-- 細かな実装ステップやTDD手順は .kiro/specs/sow/ のSOWに記載します -->

```

### 5. CLAUDE.md 参照の更新
生成した機能名と簡単な説明を用いて、アクティブな仕様リストに新規仕様を追加します。

## 初期化後の次のステップ

仕様駆動開発のワークフローに従います:
1. `/kiro:spec-requirements {feature-name}` - 要件を生成
2. `/kiro:spec-design {feature-name}` - 設計を生成（対話的承認）
3. `/kiro:spec-tasks {feature-name}` - タスクを生成（対話的承認）

## 出力形式

初期化後は次を提供します:
1. 生成された機能名とその根拠
2. プロジェクトの簡潔な要約
3. 作成されたファイルパス
4. 次に実行するコマンド: `/kiro:spec-requirements {feature-name}`
