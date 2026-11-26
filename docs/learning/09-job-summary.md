# ジョブサマリーに学習レポートを表示する

## 確認したいこと

手動実行で選んだテーマを、実行結果の **Summary** に Markdown で表示できるか確認します。

## 再現手順

1. **Actions** タブで [09 Job Summary](../../.github/workflows/09-job-summary.yml) を選び、**Run workflow** を開きます。
2. テーマを `GitHub Actions` にして実行します。実行結果の **Summary** に「学習レポート」という見出しと、学習テーマ、起動イベント `workflow_dispatch` が表示されることを確認します。
3. テーマを `GitHub API` に変えてもう一度実行し、学習テーマの表示が変わることを確認します。

## 観察結果

- 2026-11-26 のローカル検証では、ステップのシェル処理に両方のテーマを渡しました。出力ファイルの学習テーマが入力に合わせて変わり、起動イベントの行にはどちらも `workflow_dispatch` が出力されました。
- GitHub Actions で実行したら、実行 URL、コミット SHA、Summary に表示された内容をここに追記します。

## 参考資料

- [ジョブのサマリーの追加](https://docs.github.com/ja/actions/reference/workflows-and-actions/workflow-commands#adding-a-job-summary)
