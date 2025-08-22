# ブランチ戦略

## 基本ルールと命名規則

- main: 基本的に利用しない
- develop: 開発用ブランチ
- feature/[n]_[feature]: 機能開発用ブランチ。[n]は連番。[feature]は機能名。
  - タスクごとにブランチを切る
- bugfix/[n]_[feature]: バグ修正用ブランチ。[n]は連番。[feature]は機能名。
  - バグごとにブランチを切る
- release/[n]_[feature]: リリース用ブランチ。[n]は連番。[feature]は機能名。
- hotfix/[n]_[feature]: 緊急バグ修正用ブランチ。[n]は連番。[feature]は機能名。
- Claude codeが複数のブランチで並列作業を行う場合は、git worktreeを利用する
  - 参考： https://git-scm.com/docs/git-worktree

## プルリクエストの基本ルール

以下のフォーマットでプルリクエストを作成する。

```markdown
## このタスクの完了条件

## 完了条件を満たすために追加した要素 

## 特に見てもらいたい部分

```

- 開発中はdevelopブランチにマージするようにプルリクエストを出すこと
