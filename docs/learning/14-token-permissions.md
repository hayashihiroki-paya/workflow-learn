# GITHUB_TOKEN の Issue 読み取り権限

## 確認したいこと

ワークフローに `issues: read` を指定し、`GITHUB_TOKEN` で Issue API から情報を取得します。

## 再現手順

1. [14 Token Permissions](../../.github/workflows/14-token-permissions.yml) を手動実行します。
2. ログと Summary に最初の API ページで取得した Issue 数が表示されることを確認します。プルリクエストは数に含めません。
3. 権限を `issues: none` に変えて比較する場合は、非公開リポジトリで実行します。公開 Issue は匿名でも取得できるため、公開リポジトリでは権限を外しても API 呼び出しが成功する場合があります。

## 観察結果

実行時の Issue 数、権限設定、API の応答、実行 URL とコミット SHA を追記します。

## 分かったこと

このサンプルは Issue を読むだけなので `issues: read` を指定します。Issue の作成やラベル変更を行うサンプルには書き込み権限が必要です。

## 参考資料

- [ワークフローの権限を設定する](https://docs.github.com/ja/actions/using-jobs/assigning-permissions-to-jobs)
