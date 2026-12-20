# actions-cfn-demo

CloudFormationテンプレートのサンプルと、テンプレート検証を行うGitHub Actionsワークフローです。

## 構成

- `templates/sample.yaml`: 暗号化とパブリックアクセスブロックを設定したS3バケットのサンプル
- `templates/new-sample.yaml`: SQSキューのサンプル
- `templates/develop-verification.yaml`: developブランチで利用したSNSトピックの検証サンプル
- `.github/workflows/cfn-lint-changed.yml`: Pull Requestで変更されたテンプレートだけを検証するワークフロー
- `.github/workflows/cfn-lint.yml`: developへのpush後に `templates/` 配下のテンプレートをすべて検証するワークフロー

## ワークフロー

### PRで変更されたテンプレートを検証する

`.github/workflows/cfn-lint-changed.yml`は`pull_request`イベントで実行されます。テンプレート配下またはワークフロー自身が変更されたPRをトリガーとし、baseブランチとheadブランチの差分から、次の条件を満たすファイルだけを抽出して `cfn-lint` を実行します。

- `templates/`配下にある
- `.yaml`または`.yml`
- 追加・変更・コピー・リネーム対象として差分に含まれる
- 現在のhead側に存在する

削除されたファイルや、今回のPRで変更されていないテンプレートは対象外です。PR画面のChecksとして結果を確認できます。

### developへマージした後を検証する

`.github/workflows/cfn-lint.yml`は、`develop`ブランチへのpush時に実行されます。通常はPull Requestのdevelopへのマージ後に実行されるため、developに反映された状態を確認できます。

```yaml
on:
  push:
    branches:
      - develop
    paths:
      - "templates/**"
      - ".github/workflows/cfn-lint.yml"
  workflow_dispatch:
```

このワークフローは `cfn-lint templates/*.yaml` を実行し、トップレベルの `templates/*.yaml`をすべて検証します。PRで変更されたファイルだけを検査するワークフローとは異なり、マージ後のdevelopブランチ全体にあるテンプレートを対象とします。

GitHub Actions画面で実行を確認できます。これはPR作成時の変更ファイルチェックとは別のワークフローです。

## ワークフローのファイルを準備する

`pull_request`ワークフローを確実に利用するには、対象ブランチ（ここではdevelop）にも `.github/workflows/cfn-lint-changed.yml` を置く必要があります。developへのpushワークフローを初めて利用する場合も、developブランチの `.github/workflows/cfn-lint.yml` が存在する必要があります。

## developへ変更を反映する例

1. 作業ブランチを作成します。

   ```bash
   git switch develop
   git pull origin develop
   git switch -c update-template
   ```

2. `templates/`配下のテンプレートを変更してコミット・pushします。

   ```bash
   git add templates
   git commit -m "Update CloudFormation template"
   git push -u origin update-template
   ```

3. GitHubでベースブランチをdevelopに指定してPull Requestを作成します。
4. PR画面のChecksで `cfn-lint changed files`を確認します。
5. 問題がなければdevelopへマージします。
6. GitHub Actionsでdevelopへのpushとして起動した `CloudFormation lint`を確認します。

ワークフローが実行されない場合は、対象ブランチ上にワークフローファイルが存在するか、リポジトリのActions実行ポリシー、テンプレート変更が`paths`条件に一致するかを確認してください。

## ローカルでlintを実行する

```bash
python -m pip install cfn-lint
cfn-lint templates/*.yaml
```

特定のテンプレートだけを検査する場合は、ファイル名を指定します。

```bash
cfn-lint templates/sample.yaml
```
