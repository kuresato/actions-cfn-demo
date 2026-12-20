# actions-cfn-demo

CloudFormationテンプレートのサンプルと、Pull Request時に `cfn-lint` を実行するGitHub Actionsワークフローです。

## 構成

- `templates/sample.yaml`: 暗号化とパブリックアクセスブロックを設定したS3バケットのサンプル
- `.github/workflows/cfn-lint.yml`: Pull Request時にテンプレートを検証するワークフロー

## GitHubリポジトリへ公開する

GitHub CLIを利用する場合の例です。

```bash
cd actions-cfn-demo
git init
git add .
git commit -m "Add CloudFormation template and cfn-lint workflow"
gh repo create actions-cfn-demo --public --source=. --remote=origin --push
```

GitHub CLIを使わない場合は、GitHub上でリポジトリを作成し、以下を実行します。

```bash
git init
git add .
git commit -m "Add CloudFormation template and cfn-lint workflow"
git branch -M main
git remote add origin https://github.com/<owner>/<repository>.git
git push -u origin main
```

## Pull Requestでlintを実行する

1. 作業ブランチを作成します。

   ```bash
   git switch -c add-cfn-template-change
   ```

2. `templates/` 配下のテンプレートを変更してコミットします。

   ```bash
   git add templates
   git commit -m "Update CloudFormation template"
   git push -u origin add-cfn-template-change
   ```

3. GitHubでPull Requestを作成します。
4. PR画面の **Checks** または **Conversation** のステータスから、`cfn-lint` ワークフローを確認します。

ワークフローは `templates/**` またはワークフロー自身が変更されたPull Requestで実行されます。cfn-lintがエラーを検出するとジョブが失敗し、GitHub ActionsのログとPRのチェックステータスで確認できます。

## ローカルでlintを実行する

```bash
python -m pip install cfn-lint
cfn-lint templates/*.yaml
```
