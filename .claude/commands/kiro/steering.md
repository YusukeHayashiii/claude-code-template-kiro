---
description: プロジェクトの状態に基づいて Kiro のステアリング文書をインテリジェントに作成または更新する
allowed-tools: Bash, Read, Write, Edit, MultiEdit, Glob, Grep, LS
---

# Kiro ステアリング管理

仕様駆動開発のための正確なプロジェクト知識を維持するために、`.kiro/steering/` のステアリング文書をインテリジェントに作成または更新します。このコマンドは既存の文書を検出し、適切に扱います。

## 既存ファイルの確認

### 現在のステアリング文書の状況
- プロダクト概要: !`[ -f ".kiro/steering/product.md" ] && echo "✅ EXISTS - Will be updated preserving custom content" || echo "📝 Not found - Will be created"`
- 技術スタック: !`[ -f ".kiro/steering/tech.md" ] && echo "✅ EXISTS - Will be updated preserving custom content" || echo "📝 Not found - Will be created"`
- プロジェクト構造: !`[ -f ".kiro/steering/structure.md" ] && echo "✅ EXISTS - Will be updated preserving custom content" || echo "📝 Not found - Will be created"`
- カスタムステアリングファイル: !`if [ -d ".kiro/steering" ]; then count=$(find .kiro/steering -maxdepth 1 -type f -name '*.md' ! -name 'product.md' ! -name 'tech.md' ! -name 'structure.md' | grep -c .); if [ "$count" -gt 0 ]; then echo "🔧 $count custom file(s) found - Will be preserved"; else echo "📋 No custom files"; fi; else echo "📋 No steering directory yet"; fi`

## プロジェクト分析

### 現在のプロジェクト状態
- プロジェクトファイル: !`find . -path ./node_modules -prune -o -path ./.git -prune -o -path ./dist -prune -o -type f \( -name "*.py" -o -name "*.js" -o -name "*.ts" -o -name "*.jsx" -o -name "*.tsx" -o -name "*.java" -o -name "*.go" -o -name "*.rs" \) -print 2>/dev/null || echo "No source files found"`
- 設定ファイル: !`find . -maxdepth 3 \( -name "package.json" -o -name "requirements.txt" -o -name "pom.xml" -o -name "Cargo.toml" -o -name "go.mod" -o -name "pyproject.toml" -o -name "tsconfig.json" \) 2>/dev/null || echo "No config files found"`
- ドキュメント: !`find . -maxdepth 3 -path ./node_modules -prune -o -path ./.git -prune -o -path ./.kiro -prune -o \( -name "README*" -o -name "CHANGELOG*" -o -name "LICENSE*" -o -name "*.md" \) -print 2>/dev/null || echo "No documentation files found"`

### 直近の変更（更新する場合）
- 最終ステアリング更新: !`git log -1 --oneline -- .kiro/steering/ 2>/dev/null || echo "No previous steering commits"`
- 最終更新以降のコミット: !`LAST_COMMIT=$(git log -1 --format=%H -- .kiro/steering/ 2>/dev/null); if [ -n "$LAST_COMMIT" ]; then git log --oneline ${LAST_COMMIT}..HEAD --max-count=20 2>/dev/null || echo "Not a git repository"; else echo "No previous steering update found"; fi`
- ワーキングツリーの状態: !`git status --porcelain 2>/dev/null || echo "Not a git repository"`

### 既存ドキュメント
- メイン README: @README.md
- パッケージ設定: @package.json
- Python 要件: @requirements.txt
- TypeScript 設定: @tsconfig.json
- プロジェクトドキュメント: @docs/

## スマート更新戦略

上記の既存ファイル確認に基づき、このコマンドは次を行います:

### 新規ファイルの場合（"📝 Not found" と表示）
プロジェクトのあらゆる側面をカバーする包括的な初期コンテンツを生成します。

### 既存ファイルの場合（"✅ EXISTS" と表示）
1. **ユーザーのカスタマイズを保持** - 手動編集やカスタムセクション
2. **事実情報を更新** - 依存関係、ファイル構造、コマンド
3. **新しいセクションを追加** - 重要な新機能がある場合のみ
4. **非推奨の内容を明示** - 削除ではなく非推奨としてマーク
5. **書式の維持** - 既存のスタイルに合わせて整える

## コアステアリングファイルの取り込みモード

3 つのコアステアリングファイル（product.md, tech.md, structure.md）は **Always Included** を想定しており、すべての AI 対話で読み込まれて一貫したプロジェクトコンテキストを提供します。

### 取り込みモードの理解
- **Always Included（コアの既定）**: すべての対話で読み込み — 一貫した知識を保証
- **Conditional**: 一致するファイルパターンで作業する場合のみ読み込み（主にカスタムステアリング向け）  
- **Manual**: 専門的文脈で @filename 構文によりオンデマンド参照

### コアファイル戦略
- `product.md`: Always - あらゆる開発判断に事業コンテキストが必要
- `tech.md`: Always - 技術上の制約はすべてのコード生成に影響
- `structure.md`: Always - アーキテクチャの意思決定はファイル編成全体に影響

## タスク: ステアリング文書の作成または更新

### 1. プロダクト概要（`product.md`）

#### 新規ファイルの場合:
以下を含む包括的なプロダクト概要を生成:
- **Product Overview**: プロダクトの概要
- **Core Features**: 主要機能の箇条書き
- **Target Use Case**: 対象とする具体的な利用シナリオ
- **Key Value Proposition**: 独自の価値や差別化要素

#### 既存ファイルの場合:
以下がある場合のみ更新:
- **新機能** の追加
- **機能の削除** または非推奨化
- **ユースケースの変更** や対象ユーザーの変更
- **価値提案の更新** や利点の変更

### 2. 技術スタック（`tech.md`）

#### 新規ファイルの場合:
技術的な全体像を文書化:
- **アーキテクチャ**: システムのハイレベル設計
- **フロントエンド**: フレームワーク、ライブラリ、ビルドツール（該当時）
- **バックエンド**: 言語、フレームワーク、サーバ技術（該当時）
- **開発環境**: 必要ツールとセットアップ
  - ブランチ戦略については、`@.kiro/steering/branch_rule.md` を参照すること
  - ロギングについては、`@.kiro/steering/logging.md` を参照すること
- **共通コマンド**: 頻出の開発コマンド
- **環境変数**: 主要な設定変数
- **ポート構成**: 各サービスが使用する標準ポート

#### 既存ファイルの場合:
以下の変更を確認:
- **新規依存**（パッケージマネージャ経由の追加）
- **削除されたライブラリ** やフレームワーク
- **主要依存のバージョンアップ**
- **新しい開発ツール** やビルドプロセス
- **環境変数や設定の変更**
- **ポート割り当てやサービス構成の変更**

### 3. プロジェクト構造（`structure.md`）

#### 新規ファイルの場合:
コードベースの構成を概説:
- **ルートディレクトリ構成**: トップレベルの構成と説明
- **サブディレクトリ構成**: 主要ディレクトリの詳細
- **コード組織パターン**: コードの構造化方針
- **ファイル命名規約**: ファイル・ディレクトリの命名基準
- **インポート構成**: 依存/インポートの整理方針
- **主要アーキテクチャ原則**: 中核となる設計判断とパターン

#### 既存ファイルの場合:
以下の変更を確認:
- **新しいディレクトリ** や大規模な再編
- **ファイル構成パターンの変更**
- **新規/変更された命名規約**
- **更新されたアーキテクチャパターン** や原則
- **リファクタによる構造変更** やモジュール境界の見直し

## 実行手順

1. **`.kiro/steering/` ディレクトリ** が無ければ作成
2. **既存ファイルを確認** して作成モードか更新モードかを判定
3. **ネイティブツール（Glob, Grep, LS）でコードベースを分析**
4. **新規ファイル**: 包括的な初期ドキュメントを生成
5. **既存ファイル**:
   - まず現在の内容を読み取り
   - ユーザーのカスタマイズやコメントを保持
   - 事実/技術情報のみ更新
   - 既存の構成とスタイルを維持
6. **明確な Markdown** 見出しとセクションを用いる
7. **具体例を含める**（理解を助ける場合）
8. **仮定より事実を優先** — 実在するものを文書化
9. **仕様駆動開発の原則に従う**

## 重要な原則

### セキュリティガイドライン
- **機密データは含めない**: API キー、パスワード、DB 認証情報、個人情報
- **コミット前にレビュー**: ステアリング内容は常に版管理前に確認
- **チーム共有を意識**: ステアリングファイルは全協力者と共有される

### コンテンツ品質ガイドライン  
- **単一ドメインの焦点**: 各ステアリングファイルは特定領域をカバー
- **明確で記述的な内容**: 具体例と判断根拠を提供
- **定期メンテナンス**: 大きな変更の後にレビューと更新
- **実行可能な指針**: 抽象ではなく具体的なガイドにする

### 保全戦略
- **ユーザーセクション**: 標準テンプレに無いセクションは保持
- **カスタム例**: ユーザー追加の例は維持
- **コメント**: インラインコメントや注記は残す
- **書式嗜好**: 既存の Markdown スタイルに配慮

### 更新方針
- **基本は加筆**: 置換ではなく情報を追加
- **非推奨の明示**: 取り消し線や [DEPRECATED] タグで明示
- **重要変更に日付**: 主要変更には更新日時を記載
- **変更理由を説明**: なぜ更新したかを簡潔に記す

目標は、ユーザーカスタマイズを尊重しつつ常に最新を保つリビングドキュメントを維持し、ユーザーが作業喪失を心配せずに効果的な仕様駆動開発を進められるよう支援することです。
ultrathink
