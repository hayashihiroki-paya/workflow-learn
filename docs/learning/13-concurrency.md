# 同じグループの実行をキャンセルする

## 確認したいこと

`concurrency` のグループ名と `cancel-in-progress: true` によって、重複した実行がどう扱われるか確認します。

## 再現手順

1. [13 Concurrency Demo](../../.github/workflows/13-concurrency.yml) を開きます。
2. `blue` を選んで手動実行し、45 秒待つジョブを開始します。
3. 最初のジョブが実行中に、同じ `blue` でもう一度実行します。先の実行がキャンセルされ、後の実行が完了することを確認します。
4. 2 回の実行を `blue` と `green` に分けると、別のグループとして並行できることも確認します。

## 観察結果

各実行の入力、状態、実行 URL を追記します。

## 参考資料

- [ワークフローの同時実行を制御する](https://docs.github.com/ja/actions/using-jobs/using-concurrency)
