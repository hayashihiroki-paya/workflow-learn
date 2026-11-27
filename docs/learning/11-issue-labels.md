# Issue のタイトルに応じてラベルを付ける

## 確認したいこと

Issue が作成されたとき、タイトルのキーワードに応じて `GITHUB_TOKEN` でラベルを付けられるかを確認します。

## 再現手順

1. [11 Issue Topic Labels](../../.github/workflows/11-issue-labels.yml) の権限が `issues: write` に限られていることを確認します。
2. `workflow` または `action` を含むタイトルの Issue を作成し、`learning:actions` ラベルが追加されることを確認します。
3. `csv` または `data` を含むタイトルでも試します。対象キーワードがないタイトルではラベルが追加されないことを確認します。

## 観察結果

テストに使った Issue 番号、タイトル、付与されたラベル、実行 URL を追記します。

## 分かったこと

Issue タイトルは環境変数として受け取り、ラベル名は固定値から選びます。ワークフローにはラベル作成と Issue 更新に必要な `issues: write` を指定しています。

## 参考資料

- [GITHUB_TOKEN による認証](https://docs.github.com/ja/actions/security-for-github-actions/security-guides/automatic-token-authentication)
- [GitHub CLI の `gh issue edit`](https://cli.github.com/manual/gh_issue_edit)
