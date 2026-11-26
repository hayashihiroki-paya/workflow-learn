# workflow-learn

GitHub Actions の動作を、短いワークフローを実行しながら学ぶリポジトリです。まず手動実行とログの確認を試し、その後は検証テーマごとに `.github/workflows/` へ YAML ファイルを追加していきます。

## 最初のワークフロー

`.github/workflows/01-hello.yml` を作成し、次の内容を保存します。

```yaml
name: 01 Hello

on:
  workflow_dispatch:

jobs:
  hello:
    runs-on: ubuntu-latest
    steps:
      - name: Print greeting
        run: echo "Hello, GitHub Actions!"
```

1. ファイルをコミットし、GitHub のデフォルトブランチに反映します。
2. リポジトリの **Actions** タブを開き、**01 Hello** → **Run workflow** を選んで実行します。
3. 実行結果から `hello` ジョブの **Print greeting** ステップを開き、`Hello, GitHub Actions!` と表示され、ジョブが成功することを確認します。

`on` は実行のきっかけ、`jobs` は実行するジョブ、`runs-on` は実行環境、`steps` はジョブ内で順番に実行する処理です。手動実行を使うには、`workflow_dispatch` を指定したファイルがデフォルトブランチに必要です。

## 追加していくワークフロー

下表のファイル名は追加時の目安です。各ファイルに異なる `name` を付けておくと、Actions タブで目的のワークフローを見つけやすくなります。

| ファイル名 | 検証テーマ | 確認すること |
| --- | --- | --- |
| `01-hello.yml` | 手動実行、ジョブ、ステップ | 手動で実行し、ステップのログに挨拶が出る |
| `02-events.yml` | `push` と `pull_request` | 対象ブランチへの push とプルリクエストの作成でそれぞれ起動し、`github.event_name` の値が変わる |
| `03-inputs-env.yml` | 手動実行時の `inputs` と `env` | 入力欄の値を環境変数に渡し、既定値での実行と値を変えた実行でログが変わる |
| `04-conditions.yml` | `if` による条件分岐 | 手動入力を変えると、同じステップが実行されたりスキップされたりする |
| `05-jobs-outputs.yml` | `needs` とジョブの `outputs` | 先行ジョブが完了してから後続ジョブが始まり、前のジョブの出力を受け取る |
| `06-matrix.yml` | `strategy.matrix` | `ubuntu-latest` と `windows-latest` を指定し、OS ごとにジョブが作られる |
| `07-artifacts.yml` | アーティファクトのアップロードとダウンロード | ジョブで作ったファイルを別のジョブで取得でき、実行結果の画面からもダウンロードできる |
| `08-failure.yml` | コマンドの失敗と `failure()` | `exit 1` を実行したステップが失敗し、`if: ${{ failure() }}` を指定した後続ステップが実行される |

## 検証の進め方

1. 表からテーマを一つ選び、対応する YAML ファイルを `.github/workflows/` に追加します。
2. 実行前に、起動条件、実行されるジョブ、ログに出る値を予想します。
3. Actions タブで対象の実行を開き、予想と実際の結果を照らし合わせます。条件分岐や失敗時の処理は、入力や終了コードを変えて両方の結果を確認します。
4. 検証が終わったら、起動方法と確認できた動作をこの README に追記します。

## 参考資料

- [GitHub Actions のワークフロー構文](https://docs.github.com/ja/actions/writing-workflows/workflow-syntax-for-github-actions)
- [ワークフローを手動で実行する](https://docs.github.com/ja/actions/managing-workflow-runs-and-deployments/managing-workflow-runs/manually-running-a-workflow)
