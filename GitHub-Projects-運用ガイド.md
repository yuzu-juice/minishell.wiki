[Project minishell](https://github.com/users/yuzu-juice/projects/2)

## Kanban

### タスクの始め方

- タスクを開始する際は、以下の三つを実施します

  - Kanban 上でタスクを In Progress に移動させます
  - タスクの Assignees に担当者を設定します
  - ブランチをタスクの画面から作成します

- 一人が一度に担当できるタスクは一つまでとします(レビュー中のタスクは除く)

### レビューの出し方

- Pull request を作成します
- Kanban 上で、タスクを Reviewing に移動させます
- レビューが完了した場合、Pull request作成者が責任を持ってマージを行います

## Epic

Epic とは、タスク群を大きな分類でひとまとめにしたものです。

Epic は、以下のように分類します。

| Epic                  | 説明                                                        |
| --------------------- | ----------------------------------------------------------- |
| Core features         | minishell が動作するための基本的な実装のタスク群            |
| Builtin commands      | cat や echo などビルトインコマンド実装のタスク群            |
| Redirections          | リダイレクト実装のタスク群                                  |
| Pipe                  | パイプ実装のタスク群                                        |
| Signal handlers       | Ctrl-D や Ctrl-C への対応などシグナルハンドラ実装のタスク群 |
| Quotes                | シングルクオート、ダブルクオートに対応する実装のタスク群    |
| Environment variables | 環境変数に関係する実装のタスク群                            |
| Bugs                  | なおすべきバグ                                         |
| Others                | CI の設定や GitHub の設定など実装とは関係ないタスク群       |

## sub-issue

- sub-issue は、割り当てられたタスクをさらに分割して管理したい時に使います
- sub-issue は、作成必須ではありません
- sub-issue に対して、Epic や Status の設定は不要です
- sub-issue は、GitHub Projects の一覧に表示されないように設定しています
