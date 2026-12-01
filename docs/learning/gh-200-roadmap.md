# GH-200 学習ロードマップ

[Issue #1](https://github.com/hayashihiroki-paya/workflow-learn/issues/1) に挙がった練習項目を、共通の Node.js サンプルを育てながら順に学ぶ計画です。各段階でワークフローと学習記録を追加し、Actions の実行結果を記録します。

## 既存サンプルとの対応

このリポジトリには手動実行、Summary、アーティファクト、同時実行、権限などの汎用サンプルがあります。Node.js のビルドやテストを題材にした GH-200 の演習は、これから追加する段階です。

| Issue の項目 | 現状 | 次に行うこと |
| --- | --- | --- |
| #5 手動実行と入力 | `01-hello.yml` などに `workflow_dispatch` があり、`09-job-summary.yml` には選択式入力と既定値がある | Node.js 用の例で、必須の `tag` と既定値を持つ任意の `environment` を扱う |
| #14 Job Outputs | `12-csv-report.yml` は別ジョブへアーティファクトを渡す | ファイル共有とは別に、`needs.<job>.outputs` で文字列を渡す演習を追加する |
| #15 Job Summary | `09-job-summary.yml` が入力値を Summary に表示する | `>` による上書き、`>>` による追記、テスト結果の表を明示して試す |
| #17 Artifact | `12-csv-report.yml` がジョブ間で転送し、保持期間を 7 日にしている | Node.js のビルド成果物でも転送を試し、保存期間を比較する |

## 実装順

### 1. Node.js CI の土台

Issue #1 の項目 1 を実装します。小さな Node.js アプリとテストを用意し、`package-lock.json` を含めて再現可能にします。

- `package.json` に `build` と `test` スクリプトを用意する
- `src/` と `test/` に最小限の実装とテストを追加する
- `node-ci.yml` で checkout、Node.js の準備、`npm ci`、`npm test` を行う
- ログで `GITHUB_WORKSPACE` を確認する

### 2. キャッシュと Job の組み立て

Issue #1 の項目 2〜4、11、14、17 を扱います。まず Job の依存関係を理解してから、行列実行とキャッシュを加えます。

1. `node-ci-cache.yml` で `~/.npm` をキャッシュし、キーに `hashFiles('**/package-lock.json')` を使う。初回、再実行、ロックファイル変更後のキャッシュ結果を比べる。
2. `node-parallel.yml` で Build と Test に `needs` を付けず、独立した Job が並列に始まることを確認する。
3. `node-build-test.yml` で Build の後に Test を実行し、`needs` の有無による違いを確認する。
4. `node-matrix.yml` で Node.js のバージョンと OS を組み合わせ、`include` と `exclude` の結果を見る。Issue の例にある Node.js 20 / 22 / 24 と Windows 除外は試験問題の再現用として残せます。通常の CI では実装時点でサポート中の Node.js を選びます。
5. `node-job-outputs.yml` で Build Job の値を Job Output にし、依存する Job から `needs` 経由で読む。
6. `node-artifacts.yml` で生成ファイルを後続 Job に渡し、`retention-days` の設定も試す。

### 3. 入力とワークフローの再利用

Issue #1 の項目 5〜7 を続けて実装します。

1. `node-manual-inputs.yml` に、必須で既定値のない `tag` と、任意で `development` を既定値にする `environment` を定義する。
2. `reusable-node-ci.yml` を `workflow_call` で呼び出せる形にし、入力と必要な権限を定義する。
3. `call-reusable-node-ci.yml` から `uses` と `with` で呼び出し、値が呼び出し先に届くことを確認する。

### 4. Integration Test と Service Container

Issue #1 の項目 8 を実装します。Node.js に Redis クライアントを追加し、Job の `services` で Redis を起動して接続確認を行います。ポート、環境変数、health check の有無を順に変えて挙動を記録します。

### 5. 自作 Action

Issue #1 の項目 12、10、9 をこの順で進めます。

1. `.github/actions/node-check/` に Composite Action を作り、インストール、ビルド、テストをまとめる。
2. `.github/actions/label-summary/` に JavaScript Action を作り、`action.yml` の入力を受け取って Summary に結果を書く。
3. `.github/actions/workspace-report/` に Docker Container Action を作り、Dockerfile と起動スクリプトから `GITHUB_WORKSPACE` のファイルを読み書きする。

### 6. Environment、Summary、YAML 再利用

Issue #1 の項目 13、15、16 を扱います。Environment の保護設定は GitHub のリポジトリ設定でも必要なため、ワークフロー側の設定と画面側の設定を別々に記録します。デプロイ先は学習用の表示処理にし、実サービスへのデプロイや実シークレットの使用は演習に含めません。

- `environment-deploy.yml` で staging と production の Environment を選択する
- `job-summary-table.yml` で Summary を一度上書きし、その後に追記してテスト結果を表にする
- `yaml-anchors.yml` で共通 `env` を Anchor と Alias で再利用する

### 7. Repository Secret API

Issue #1 の項目 18 は最後の任意演習にします。Repository Public Key を取得し、テスト用のダミー値を libsodium の sealed box で暗号化して Secret 更新 API に送る流れを確認します。専用の学習用リポジトリと最小権限のトークンを使い、実シークレットを読み出したりログへ出したりしない設計にします。

## Issue で優先された項目

Issue にある優先順は Matrix、Composite Action、Environment 付き Deploy、Job Outputs、Job Summary です。Job Summary は既存サンプルを拡張して確認し、残る項目は Node.js CI の土台と Job 間の依存関係を学んだ後に実装します。

## 学習記録に残す内容

各サンプルの Markdown に、確認したいこと、再現手順、期待結果、実際のログや Summary、実行 URL、コミット SHA を記録します。キャッシュや matrix のように複数条件を比較する演習では、条件ごとに結果を残します。
