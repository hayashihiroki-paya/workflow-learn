# 定期実行と手動実行を比べる

## 確認したいこと

`schedule` の cron 式で平日の UTC 時刻に起動する設定と、手動実行との違いを確認します。

## 再現手順

1. [10 Scheduled Report](../../.github/workflows/10-scheduled-report.yml) を開き、`13 9 * * 1-5` が月曜から金曜の 09:13 UTC を表すことを確認します。
2. Actions タブから手動実行し、Summary に `workflow_dispatch`、`manual`、UTC の実行時刻が表示されることを確認します。
3. 定期実行後は Summary の起動方法が `schedule` になり、cron 式が表示されることを確認します。

GitHub の定期実行は指定時刻より遅れて始まる場合があります。手動実行なら cron 時刻を待たずに、レポート出力を確認できます。

## 観察結果

実行日、起動イベント、実行 URL、コミット SHA を追記します。

## 参考資料

- [イベントをトリガーする](https://docs.github.com/ja/actions/using-workflows/events-that-trigger-workflows#schedule)
