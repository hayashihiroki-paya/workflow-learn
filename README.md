# workflow-learn

GitHub Actions の動作や使い道を、小さなワークフローで試す学習リポジトリです。CI/CD に加え、定期処理、レポート作成、Issue の整理なども扱います。検証ごとに再現手順と観察結果を残し、[学習記録の例](docs/learning/09-job-summary.md) のように後から参照できるようにします。

## 最初のワークフロー

1. リポジトリの **Actions** タブを開き、[01 Hello](.github/workflows/01-hello.yml) → **Run workflow** を選んで実行します。
2. 実行結果から `hello` ジョブの **Print greeting** ステップを開き、`Hello, GitHub Actions!` と表示され、ジョブが成功することを確認します。

`on` は実行のきっかけ、`jobs` は実行するジョブ、`runs-on` は実行環境、`steps` はジョブ内で順番に実行する処理です。手動実行を使うには、`workflow_dispatch` を指定したファイルがデフォルトブランチに必要です。

`echo` などステップの出力は、実行履歴からジョブとステップを開くと確認できます。`$GITHUB_STEP_SUMMARY` に書いた内容は実行結果の **Summary** に表示されます。GitHub Mobile でも同じ実行履歴から確認できます。

## 追加していくワークフロー

下表のファイル名は追加時の目安です。各ファイルに異なる `name` を付けておくと、Actions タブで目的のワークフローを見つけやすくなります。

| ファイル名 | 検証テーマ | 確認すること |
| --- | --- | --- |
| [`01-hello.yml`](.github/workflows/01-hello.yml) | 手動実行、ジョブ、ステップ | 手動で実行し、ステップのログに挨拶が出る |
| `02-events.yml` | `push` と `pull_request` | 対象ブランチへの push とプルリクエストの作成でそれぞれ起動し、`github.event_name` の値が変わる |
| `03-inputs-env.yml` | 手動実行時の `inputs` と `env` | 入力欄の値を環境変数に渡し、既定値での実行と値を変えた実行でログが変わる |
| `04-conditions.yml` | `if` による条件分岐 | 手動入力を変えると、同じステップが実行されたりスキップされたりする |
| `05-jobs-outputs.yml` | `needs` とジョブの `outputs` | 先行ジョブが完了してから後続ジョブが始まり、前のジョブの出力を受け取る |
| `06-matrix.yml` | `strategy.matrix` | `ubuntu-latest` と `windows-latest` を指定し、OS ごとにジョブが作られる |
| `07-artifacts.yml` | アーティファクトのアップロードとダウンロード | ジョブで作ったファイルを別のジョブで取得でき、実行結果の画面からもダウンロードできる |
| `08-failure.yml` | コマンドの失敗と `failure()` | `exit 1` を実行したステップが失敗し、`if: ${{ failure() }}` を指定した後続ステップが実行される |
| [`10-scheduled-report.yml`](.github/workflows/10-scheduled-report.yml) | `schedule` と UTC | 手動実行と定期実行で起動方法と時刻が Summary に記録される |
| [`11-issue-labels.yml`](.github/workflows/11-issue-labels.yml) | Issue イベントと `GITHUB_TOKEN` | タイトルに `workflow`、`action`、`csv`、`data` が含まれる Issue に固定ラベルが付く |
| [`12-csv-report.yml`](.github/workflows/12-csv-report.yml) | CSV 集計とアーティファクト | 集計ジョブの CSV を別ジョブでダウンロードできる |
| [`13-concurrency.yml`](.github/workflows/13-concurrency.yml) | 同時実行の制御 | 同じグループで再実行すると、先に実行中だったジョブがキャンセルされる |
| [`14-token-permissions.yml`](.github/workflows/14-token-permissions.yml) | `GITHUB_TOKEN` の権限 | `issues: read` を指定したトークンで Issue API を読める |

## 用途から探す

| 用途 | 試すこと | サンプル・学習記録 |
| --- | --- | --- |
| レポート作成 | 手動実行で選んだ値を、実行結果の Summary に Markdown で表示する | [ワークフロー](.github/workflows/09-job-summary.yml) · [学習記録](docs/learning/09-job-summary.md) |
| 定期処理 | 平日の UTC 時刻で起動し、実行時刻を Summary に記録する | [ワークフロー](.github/workflows/10-scheduled-report.yml) · [学習記録](docs/learning/10-scheduled-report.md) |
| Issue の整理 | Issue のタイトルに応じて、決められたラベルを付ける | [ワークフロー](.github/workflows/11-issue-labels.yml) · [学習記録](docs/learning/11-issue-labels.md) |
| データ処理 | CSV を集計し、別のジョブでレポートの成果物を受け取る | [ワークフロー](.github/workflows/12-csv-report.yml) · [学習記録](docs/learning/12-csv-report.md) |
| 実行の制御 | 同じグループの実行を重ね、`concurrency` によるキャンセルを確認する | [ワークフロー](.github/workflows/13-concurrency.yml) · [学習記録](docs/learning/13-concurrency.md) |
| 権限 | `issues: read` を付けた `GITHUB_TOKEN` で Issue API を読む | [ワークフロー](.github/workflows/14-token-permissions.yml) · [学習記録](docs/learning/14-token-permissions.md) |
| CI/CD | プルリクエストでテストを実行し、リリース時にビルド成果物を生成する | 追加予定 |

GH-200 の Node.js CI、Reusable Workflow、Service Container、自作 Action などの学習順は、[GH-200 学習ロードマップ](docs/learning/gh-200-roadmap.md) にまとめています。

## 検証の進め方

1. テーマを一つ選び、既存のサンプルを使うか、対応する YAML ファイルを `.github/workflows/` に追加します。
2. 実行前に、起動条件、実行されるジョブ、ログに出る値を予想します。
3. Actions タブで対象の実行を開き、予想と実際の結果を照らし合わせます。条件分岐や失敗時の処理は、入力や終了コードを変えて両方の結果を確認します。
4. [学習記録テンプレート](docs/learning/template.md) を `docs/learning/` に複製し、ワークフローと同じ名前で `.md` ファイルにします。再現手順、期待した動作、観察した結果、実行 URL とコミット SHA を残し、この README の表からリンクします。

ログや成果物には保存期間があるため、後から参照したい出力や差分は学習記録にも残します。同じ検証をやり直したときは、日付と実行条件を添えて結果を追記します。

## 参考資料

- [GitHub Actions のワークフロー構文](https://docs.github.com/ja/actions/writing-workflows/workflow-syntax-for-github-actions)
- [ワークフローを手動で実行する](https://docs.github.com/ja/actions/managing-workflow-runs-and-deployments/managing-workflow-runs/manually-running-a-workflow)
