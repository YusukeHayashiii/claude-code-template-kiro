---
description: 仕様のための包括的な要件を生成する
allowed-tools: Bash, Glob, Grep, LS, Read, Write, Edit, MultiEdit, Update, WebSearch, WebFetch
argument-hint: <feature-name>
---

# 要件生成

機能: **$ARGUMENTS** に対して、包括的な要件を生成します。

## コンテキスト検証

### ステアリングコンテキスト
- アーキテクチャコンテキスト: @.kiro/steering/structure.md
- 技術的制約: @.kiro/steering/tech.md
- プロダクトコンテキスト: @.kiro/steering/product.md
- カスタム・ステアリング: .kiro/steering/ から「Always」モードのカスタム・ステアリングファイルをすべて読み込む

### 既存の仕様コンテキスト
- 現在の仕様ディレクトリ: !`ls -la .kiro/specs/$ARGUMENTS/`
- 現在の要件: @.kiro/specs/$ARGUMENTS/requirements.md
- 仕様メタデータ: @.kiro/specs/$ARGUMENTS/spec.json

## タスク: 初期要件の生成

機能アイデアに基づいてEARS形式の初期要件セットを生成し、その後ユーザーと反復して完全かつ正確になるまで洗練します。

この段階ではコードの探索に注力しません。代わりに、後で設計に変換される要件の記述に集中します。

### 要件生成ガイドライン
1. **コア機能に集中**: ユーザーのアイデアから本質的な機能を起点にする
2. **EARS形式を使用**: すべての受け入れ条件は正式なEARS構文を用いる
3. **逐次質問はしない**: まず初期版を生成し、ユーザーフィードバックで反復する
4. **扱いやすく保つ**: レビューで拡張できる堅実な土台を作る

### 1. EARS形式の要件

**EARS (Easy Approach to Requirements Syntax)** は受け入れ条件に必須の形式です:

**主要なEARSパターン:**
- WHEN [event/condition] THEN [system] SHALL [response]
- IF [precondition/state] THEN [system] SHALL [response]
- WHILE [ongoing condition] THE [system] SHALL [continuous behavior]
- WHERE [location/context/trigger] THE [system] SHALL [contextual behavior]

**組み合わせパターン:**
- WHEN [event] AND [additional condition] THEN [system] SHALL [response]
- IF [condition] AND [additional condition] THEN [system] SHALL [response]

### 2. 要件ドキュメントの構成
spec.json に指定された言語で requirements.md を生成します（`@.kiro/specs/$ARGUMENTS/spec.json` の "language" フィールドを確認）:

```markdown
# 要件ドキュメント

## はじめに
[機能とそのビジネス価値を明確に要約する]

## 要件

### 要件1: [主要な機能領域]
**ユーザーストーリー:** [役割] として、[機能] を望む。なぜなら [便益] のため。

#### 受け入れ条件
このセクションはEARS要件を含むこと

1. WHEN [event] THEN [system] SHALL [response]
2. IF [precondition] THEN [system] SHALL [response]
3. WHILE [ongoing condition] THE [system] SHALL [continuous behavior]
4. WHERE [location/context/trigger] THE [system] SHALL [contextual behavior]

### 要件2: [次の主要な機能領域]
**ユーザーストーリー:** [役割] として、[機能] を望む。なぜなら [便益] のため。

1. WHEN [event] THEN [system] SHALL [response]
2. WHEN [event] AND [condition] THEN [system] SHALL [response]

### 要件3: [その他の主要領域]
[主要な機能領域ごとにパターンを継続]
```

### 3. メタデータの更新
spec.json を以下のように更新します:
```json
{
  "phase": "requirements-generated",
  "approvals": {
    "requirements": {
      "generated": true,
      "approved": false
    }
  },
  "updated_at": "current_timestamp"
}
```

### 4. ドキュメント生成のみ
生成するのは要件ドキュメントの内容のみです。レビューや承認手順はドキュメントファイル自体に含めないでください。

---

## 次のフェーズ: 対話的承認

requirements.md を生成した後、要件をレビューして以下から選択します:

**要件が良好に見える場合:**
`/kiro:spec-design $ARGUMENTS -y` を実行して設計フェーズへ進む

**要件の修正が必要な場合:**
変更を依頼し、修正後にこのコマンドを再実行

`-y` フラグは要件を自動承認し、設計を直接生成します。レビューの厳格さを維持しつつワークフローを効率化します。

## 手順

1. **spec.json の言語を確認** - メタデータに指定された言語を使用
2. **初期要件を生成** - 逐次質問をせず、機能アイデアに基づいて作成
3. **EARS形式を適用** - すべての受け入れ条件に正しいEARS構文を使用
4. **コア機能に集中** - 本質的な機能とユーザーワークフローから開始
5. **明確に構造化** - 関連機能を論理的な要件領域にグルーピング
6. **テスト可能にする** - 各受け入れ条件は検証可能であること
7. **追跡メタデータを更新** - 完了時に更新

設計フェーズの堅実な土台となる要件を、機能アイデアのコア機能に焦点を当てて生成してください。
think
