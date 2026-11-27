# CSV を集計して別ジョブで受け取る

## 確認したいこと

CSV の時間数をテーマ別に集計し、生成したファイルを別のジョブにアーティファクトとして渡せるか確認します。

## 再現手順

1. [12 CSV Report](../../.github/workflows/12-csv-report.yml) を手動実行します。
2. `aggregate` ジョブの Summary にテーマごとの合計が出ることを確認します。
3. `review` ジョブが `learning-hours-report` アーティファクトをダウンロードし、ログに `report.csv` の内容を表示することを確認します。
4. 実行結果の Artifacts から `learning-hours-report` をダウンロードし、CSV を開きます。

## 観察結果

入力 CSV の行数、集計結果、ダウンロードした内容、実行 URL とコミット SHA を記録します。

## 分かったこと

ジョブはそれぞれ独立した実行環境で動くため、別ジョブへファイルを渡すにはアーティファクトを使います。サンプルでは保存期間を 7 日にしています。

## 参考資料

- [ワークフロー成果物を使ってデータを共有する](https://docs.github.com/ja/actions/using-workflows/storing-workflow-data-as-artifacts)
