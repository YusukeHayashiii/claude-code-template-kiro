# Claude Code 仕様駆動開発

Claude Code のスラッシュコマンド、フック、エージェントを用いた Kiro スタイルの仕様駆動開発の実装。
このプロジェクトでのすべてのドキュメントは「リビングドキュメント」として扱い、定期的に見直し、更新される前提で扱う。

## プロジェクトのコンテキスト

### パス

- Steering: `.kiro/steering/`
- Specs: `.kiro/specs/`
- Commands: `.claude/commands/`

### Steering と Specification

**Steering** (`.kiro/steering/`) - プロジェクト全体のルールとコンテキストで AI を誘導する  
**Specs** (`.kiro/specs/`) - 個別機能の開発プロセスを形式化する

### アクティブな仕様

- アクティブな仕様は `.kiro/specs/` を確認
- 進捗の確認には `/kiro:spec-status [feature-name]` を使用

## プロジェクト全体のガイドライン

- **英語で思考し、日本語で出力する**: 思考は英語、回答の生成は日本語で行うように
- **Claude Code Action**: GitHub Actions 経由で作業する際は、日本語で応答してプロジェクトの言語方針と整合させる
- **Serena MCP ツールの利用**: コードベース検索・解析・編集では Serena のセマンティックコーディングツール（mcp__serena__*）を優先的に使用し、効率的かつ正確に操作する
- **Gemini Google Search の利用**: 調査・情報収集のための Web 検索では `mcp__gemini-google-search__google_search` を優先的に使用する
- **実装時は context7 を優先**: コード実装時は context7 のmcpを使うことを優先し、コード生成品質と技術的正確性を高める

## ワークフロー

### フェーズ0: Steering（任意）

`/kiro:steering` - ステアリング文書を作成・更新

**注意**: 新機能や小規模な追加では任意。`spec-init` に直接進んでもよい。

> 実務上の推奨: 作業開始時は `/kiro:steering` を先に実行し、最新のステアリング文書を AI に読み込ませる。

### フェーズ1: 仕様作成

1. `/kiro:spec-init [detailed description]` - 詳細なプロジェクト記述で仕様を初期化
2. `/kiro:spec-requirements [feature]` - 要件文書を生成
3. `/kiro:spec-design [feature]` - 対話式: "requirements.mdをレビューしましたか？ [y/N]"
4. `/kiro:spec-tasks [feature]` - 対話式: 要件と設計のレビュー済みを確認

### フェーズ2: 開発実装

開発の流れ

- `/kiro:spec-status [feature]` - 実装前に現在の進捗とフェーズを確認する
- 実装を行う前にSOWを作成する。SOWは `.kiro/specs/sow/` ディレクトリに作成する
  - sowのファイル名は `[n]_[feature].md` とする（[n]は連番、[feature]は機能名）
  - ブランチ名は `feature/[n]_[feature]` とする（[n]は連番、[feature]は機能名）
- プルリクエストを出す前に、実装内容をドキュメントにまとめ、 `.kiro/specs/dev_log/` ディレクトリに保存する
- **プルリクエスト作成前に必須**: 以下のドキュメント更新プロセスを実行する
  1. 各種ドキュメントの内容を調査し、更新が必要な箇所を特定
  2. 実装した機能に関連する設定・技術仕様の変更を各ドキュメントに反映
- 上記の流れを繰り返す

## 開発内部のルール

1. **ステアリングの検討**: 大規模な開発前に `/kiro:steering` を実行（新機能では任意）
2. **3段階の承認ワークフローに従う**: 要件 → 設計 → タスク → 実装
3. **承認必須**: 各フェーズは人によるレビューが必要（対話プロンプトまたは手動）
4. **フェーズのスキップ禁止**: 設計には承認済み要件、タスクには承認済み設計が必要
5. **タスクの状態更新**: 作業したタスクは完了としてマークする
6. **ステアリングの最新化**: 重要な変更後に `/kiro:steering` を実行
7. **仕様適合性の確認**: 整合性の検証に `/kiro:spec-status` を使用
8. **ブランチ戦略**: `.kiro/steering/branch_rule.md` に定義したブランチ運用に従う  
9. **Pull Request 作成**: Claude Code は `gh pr create` コマンドで GitHub PR を作成可能。手動作成は不要
10. **セッション構成**: AI 支援作業と人間のプロジェクト管理作業を分離する
11. **ネクストアクション**: 開発を中断する場合は、`@.kiro/specs/next_action.md` に再開後に行うタスクを明記する

## ステアリング設定

### 現在のステアリングファイル

`/kiro:steering` コマンドで管理。ここでの更新はコマンドの変更を反映します。

### 有効なステアリングファイル

- `product.md`: 常に含める - 製品のコンテキストと事業目標
- `tech.md`: 常に含める - 技術スタックとアーキテクチャ上の意思決定
- `structure.md`: 常に含める - ファイル構成とコードパターン

### 取り込みモード

- **Always**: すべての対話で読み込む（デフォルト）
- **Conditional**: 特定のファイルパターンで読み込む（例: "*.test.js"）
- **Manual**: `@filename.md` 記法で参照
