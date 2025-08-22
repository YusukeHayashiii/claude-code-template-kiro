---
description: TDD手法を用いてSOW（詳細）タスクを実行する
allowed-tools: Bash, Read, Write, Edit, MultiEdit, Grep, Glob, LS, WebFetch
argument-hint: <feature-name> <task-numbers>
---

# TDDでSOWタスクを実行

Kent Beckのテスト駆動開発手法を用いて、仕様から実装タスクを実行します。

## 引数: $ARGUMENTS

## 現在の仕様
利用可能な仕様: !`ls .kiro/specs/ 2>/dev/null || echo "No specs found"`

## 手順

### ヘルプモード (--help)
引数に"--help"が含まれる場合、使用方法を表示します:
```
/kiro:spec-impl <feature-name> <task-numbers>

例:
  /kiro:spec-impl auth-system 1.1            # タスク 1.1 を実行
  /kiro:spec-impl auth-system 1,2,3          # タスク 1, 2, 3 を実行
  /kiro:spec-impl auth-system --all          # 保留中の全タスクを実行
```

### 実行前の検証
機能名: !`echo "$ARGUMENTS" | awk '{print $1}'`

必須ファイルの存在を検証:
- 要件: !`FEATURE=$(echo "$ARGUMENTS" | awk '{print $1}'); [ -n "$FEATURE" ] && [ -f ".kiro/specs/$FEATURE/requirements.md" ] && echo "Found" || echo "Missing"`
- 設計: !`FEATURE=$(echo "$ARGUMENTS" | awk '{print $1}'); [ -n "$FEATURE" ] && [ -f ".kiro/specs/$FEATURE/design.md" ] && echo "Found" || echo "Missing"`
- タスク: !`FEATURE=$(echo "$ARGUMENTS" | awk '{print $1}'); [ -n "$FEATURE" ] && [ -f ".kiro/specs/$FEATURE/tasks.md" ] && echo "Found" || echo "Missing"`
- メタデータ: !`FEATURE=$(echo "$ARGUMENTS" | awk '{print $1}'); [ -n "$FEATURE" ] && [ -f ".kiro/specs/$FEATURE/spec.json" ] && echo "Found" || echo "Missing"`
- SOW（詳細タスク）: !`FEATURE=$(echo "$ARGUMENTS" | awk '{print $1}'); [ -n "$FEATURE" ] && ls .kiro/specs/sow/*_${FEATURE}.md >/dev/null 2>&1 && echo "Found" || echo "Optional"`

### コンテキストの読み込み
**実行前に必要な内容をすべて読み込みます:**

**コア・ステアリング:**
- 構造: @.kiro/steering/structure.md
- 技術スタック: @.kiro/steering/tech.md  
- プロダクト: @.kiro/steering/product.md

**カスタム・ステアリング:**
追加ファイル: !`find .kiro/steering -name "*.md" ! -name "structure.md" ! -name "tech.md" ! -name "product.md" 2>/dev/null || echo "None"`

**仕様ドキュメント:**
機能ディレクトリ: !`echo "$ARGUMENTS" | awk '{print $1}'`
- 要件: @.kiro/specs/[FEATURE]/requirements.md
- 設計: @.kiro/specs/[FEATURE]/design.md
- タスク（機能レベル）: @.kiro/specs/[FEATURE]/tasks.md
- SOW（詳細レベル）: @.kiro/specs/sow/[n]_[FEATURE].md（最新を使用）

**注意**: [FEATURE] は実行時に実際の機能名に置き換えられます

### タスク実行
1. 引数から機能名とタスク番号を解析
2. すべてのコンテキストを読み込み（ステアリング + 仕様ドキュメント）
3. 実行対象のチェックボックスを抽出:
   - 優先（SOW 最新）: !`FEATURE=$(echo "$ARGUMENTS" | awk '{print $1}'); if [ -n "$FEATURE" ]; then LATEST=$(ls -1 .kiro/specs/sow/*_${FEATURE}.md 2>/dev/null | sed -n 's#^.*/\([0-9]\+\)_.*#\1#p' | sort -n | tail -1); if [ -n "$LATEST" ]; then grep -n "^- \\[ \\]\\|- \\[x\\]" ".kiro/specs/sow/${LATEST}_${FEATURE}.md"; else echo "SOW not found"; fi; else echo "No feature specified"; fi`
   - フォールバック（全体タスク）: !`FEATURE=$(echo "$ARGUMENTS" | awk '{print $1}'); [ -n "$FEATURE" ] && [ -f ".kiro/specs/$FEATURE/tasks.md" ] && grep -n "^- \\[ \\]\\|- \\[x\\]" .kiro/specs/$FEATURE/tasks.md || echo "No feature specified"`
4. 各チェックボックスをTDD手法で順次実行

### 各タスクのチェックボックスごとに
TDD手法に従って直接実行します:

**実装手順:**
1. プロジェクトコンテキストを読み込み（最初にこれらのファイルを読む）:
   - 構造: .kiro/steering/structure.md  
   - 技術スタック: .kiro/steering/tech.md
   - プロダクト: .kiro/steering/product.md
   - カスタム・ステアリングファイル: !`find .kiro/steering -name "*.md" ! -name "structure.md" ! -name "tech.md" ! -name "product.md" 2>/dev/null || echo "None"`
   - 仕様メタデータ: .kiro/specs/[FEATURE]/spec.json
   - 要件: .kiro/specs/[FEATURE]/requirements.md
   - 設計: .kiro/specs/[FEATURE]/design.md
   - 機能レベルのタスク: .kiro/specs/[FEATURE]/tasks.md
   - 詳細タスク（SOW）: .kiro/specs/sow/[n]_[FEATURE].md（最新が存在する場合）

2. 各特定タスクに対する**TDD実装**:
   - **RED**: 先に失敗するテストを書く
   - **GREEN**: テストが通る最小限のコードを書く
   - **REFACTOR**: コード構造を整理・改善する

3. **タスク完了**:
   - すべてのテストが通ることを確認
   - SOW のチェックボックスを更新（`.kiro/specs/sow/[FEATURE].md` の `- [ ]` → `- [x]`）
   - （任意）大タスクが完了した場合は `.kiro/specs/[FEATURE]/tasks.md` を更新
   - 既存テストでリグレッションがないことを確認

**各タスクについて:**
- SOW から該当チェックボックスの内容を正確に抽出（なければ tasks.md）
- Kent BeckのTDD手法を厳密に遵守
- 特定タスクの要件のみを実装
- コード品質とテストカバレッジを維持

## 実装ロジック

1. **引数の解析**:
   - 機能名: 第1引数
   - タスク番号: 第2引数（サポート: "1", "1,2,3", "--all"）

2. **検証**:
   - 仕様ディレクトリが存在する
   - 必須ファイル（requirements.md, design.md, tasks.md, spec.json）が存在する
   - 仕様が実装承認済みである

3. **実行**:
   - まずすべてのファイル内容をメモリに読み込む
   - 実装のための完全なコンテキストを構築
   - SOW を基準に各タスクをTDD手法で順番に実行（SOW がない場合は tasks.md を対象）
   - 各タスク実装はプロジェクトの完全な知識を受け取る

## エラーハンドリング

- 仕様が見つからない: 先に /kiro:spec-init を実行
- 未承認: 先に仕様ワークフローを完了
- タスク失敗: チェックボックスは未完のまま、エラーを表示

## 成功指標

- 選択したチェックボックスが SOW で [x] になっている（推奨）
- （任意）大タスク単位で tasks.md の該当項目が [x] になっている
- テストが通る
- リグレッションがない
