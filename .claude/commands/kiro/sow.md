---
description: ブランチ実装ごとのSOW（Statement of Work）を作成・更新する
allowed-tools: Bash, Read, Write, Edit, MultiEdit, Grep, Glob, LS, Update
argument-hint: <feature> [--title "..."] [--branch <name>]
---

# /kiro:sow — ブランチ実装用 SOW 作成

指定した機能の「ブランチ実装」単位で SOW を新規作成します（既存があれば更新）。
SOW は `.kiro/specs/sow/` 配下に、`[n]_[feature].md` 形式で保存します。

## 入力: $ARGUMENTS

- 機能名（必須）: 第1引数（例: `auth-password-reset`）
- オプション:
  - `--title "..."` 見出しタイトル（省略時はブランチ名を使用）
  - `--branch <name>` 明示的なブランチ名（省略時は `feature/[n]_<feature>` を自動採番）

## 出力

- SOWファイル: `.kiro/specs/sow/[n]_<feature>.md`
- 推奨ブランチ名: `feature/[n]_<feature>`

## 事前チェック

- SOW ディレクトリの存在を確認/作成: !`mkdir -p .kiro/specs/sow && echo OK`
- 既存 SOW の採番状況を確認: !`ls -1 .kiro/specs/sow 2>/dev/null | sed -n 's/^\([0-9]\+\)_.*/\1/p' | sort -n | tail -1 || echo 0`

## 採番ロジック（例）

- 次の番号 `N` を決定:
  - !`N=$(ls -1 .kiro/specs/sow 2>/dev/null | sed -n 's/^\([0-9]\+\)_.*/\1/p' | sort -n | tail -1); echo $(( ${N:-0} + 1 ))`
- 推奨ブランチ名を生成:
  - !`FEATURE=$(echo "$ARGUMENTS" | awk '{print $1}'); N=$(ls -1 .kiro/specs/sow 2>/dev/null | sed -n 's/^\([0-9]\+\)_.*/\1/p' | sort -n | tail -1); N=$(( ${N:-0} + 1 )); echo feature/${N}_$FEATURE`

## 生成テンプレート

以下のテンプレートで SOW を作成します（必要に応じて編集）。

```markdown
# SOW: [${N}] ${FEATURE}

ブランチ: feature/${N}_${FEATURE}
タイトル: ${TITLE:-feature/${N}_${FEATURE}}

## 概要
- 目的:
- 範囲:
- 期待する成果物:

## 依存関係と影響範囲
- 依存関係: 
- 影響範囲: [API / FE / DB Migration など]

## 対応 EARS 要件
- 例: 5.1, 5.2, 5.4（`tasks.md` の集約に対応）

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

## 実行手順（コマンド内の流れ）

1. 引数から `FEATURE`、オプションから `TITLE` と `BRANCH` を解析
2. 次の採番 `N` を決定
3. 出力パス `.kiro/specs/sow/${N}_${FEATURE}.md` を決定
4. 上記テンプレートで新規作成（既存なら該当セクション更新）
5. 最後に、作成した SOW のパスと推奨ブランチ名を表示

## メモ

- 実装実行（`/kiro:spec-impl`）は、SOW のチェックボックスを優先ターゲットとします
- `tasks.md` は機能全体の計画を記載し、個々のブランチ実装は本 SOW で詳細化します
