# Azure App Service 静的サイト ZIP デプロイ

**日本語** | [English](README.en.md) | [中文](README.zh-CN.md)

HAL東京の授業で、HTML/CSS の静的Webサイトを Azure App Service に ZIP デプロイした記録です。
あわせて、授業中にクラスで発生した Azure for Students のリージョン制限エラーの原因と対処法もまとめています。

## 概要

| 項目 | 内容 |
| --- | --- |
| サブスクリプション | Azure for Students |
| サービス | Azure App Service（Web アプリ） |
| リージョン | Japan East |
| OS | Windows |
| App Service プラン | B1 |
| ランタイム スタック | Node（~24） |
| デプロイ方法 | Kudu の Zip Push Deploy |
| 作業日 | 2026年10月26日 |

## ディレクトリ構成

```
site/
├── index.html
├── about.html
├── style.css
└── images/
    └── photo.jpg
```

`index.html` と `about.html` は共通のナビゲーション（Home / About）を持ち、`style.css` でスタイルを適用しています。

## デプロイ手順

### 1. Web アプリの作成

Azure ポータルで以下の内容のリソースを作成しました。

- リソースグループ：`PI52A-04-TEST01`
- Web アプリ：`pi52a-04-test`
- 公開モデル：コード
- OS：Windows / リージョン：Japan East

### 2. ZIP ファイルの作成

`site/` フォルダの中身（`index.html`、`about.html`、`style.css`、`images/`）を選択して ZIP に圧縮します。
フォルダごと圧縮するのではなく、ZIP のルートに `index.html` が来る形にします。

### 3. Kudu を開く

Azure ポータル →「開発ツール」→「高度なツール」→「移動」をクリックすると、
`<アプリ名>.scm.azurewebsites.net` の Kudu 管理画面が開きます。

### 4. Zip Push Deploy でアップロード

Kudu 上部メニューの「Tools」→「Zip Push Deploy」を開き、ZIP ファイルを画面下部の領域にドラッグ＆ドロップします。
ZIP は自動的に `/site/wwwroot` に展開されます。

デプロイログでは以下の流れが確認できました。

```
Created via a push deployment
Updating submodules.
Preparing deployment for commit id '...'
Generating deployment script.
Running deployment command...
Running post deployment command(s)...
Triggering recycle (preview mode disabled).
Deployment successful.
```

### 5. 動作確認

Azure ポータルの「概要」→「参照」（または既定のドメイン）からサイトを開き、次の点を確認しました。

- トップページの見出し・本文が表示される
- 画像が表示される
- Home / About のページ遷移ができる
- CSS が適用されている

## トラブルシューティング：リージョン制限エラー

### 症状

授業中、クラスの複数名で Web アプリ作成時に次のエラーが発生しました。

```
RequestDisallowedByAzure
このポリシーは、サブスクリプションでリソースをデプロイできる、利用可能な最適なリージョンのセットを規定するものです。
```

- リージョンの選択肢には Japan East が表示され、選択もできる
- しかし「作成」後のデプロイ段階で失敗する
- リソースグループは Japan East で作成できる

### 原因

Azure for Students のサブスクリプションには、Microsoft 側で
**Allowed resource deployment regions（許可されているリソースのデプロイ リージョン）** という Azure Policy が割り当てられています。

- デプロイ可能なリージョンが通常5つ程度に制限される
- 許可されるリージョンの組み合わせはサブスクリプションごとに異なる
- 学生側でこのポリシー割り当てを変更することはできない

リソースグループはリソースを入れる「入れ物」なのでリージョン制限の対象にならず、
Web アプリや App Service プランなどの実リソースを作成する段階でブロックされます。

### 許可リージョンの確認方法

Azure ポータル →「ポリシー」→ 左メニュー「作成」を展開 →「割り当て」
→「Allowed resource deployment regions」→「パラメーター」タブ

`Allowed locations` に表示されているリージョンが、そのサブスクリプションで使えるリージョンです。
デプロイ失敗時のエラー詳細（JSON）にも許可リージョンの一覧が含まれています。

### 対処

1. 失敗したリソースが残っている場合は、リソースグループごと削除する
2. Web アプリの「地域」を許可リスト内のリージョン（例：East Asia、Korea Central）に変更する
3. App Service プランは既存のものを使わず「新規作成」する（プランは Web アプリと同じリージョンになる）

リージョンが変わっても、その後の ZIP デプロイ手順は同じです。

## 学んだこと

- App Service（Windows）では、`/site/wwwroot` に置いた `index.html` が既定のドキュメントとして配信される
- Kudu（SCM サイト）でファイル構成やデプロイ履歴を確認できる
- Zip Push Deploy を使うと、ドラッグ＆ドロップだけでファイルを展開・デプロイできる
- サブスクリプションに割り当てられた Azure Policy によって、作成できるリソースやリージョンが制御される
- エラーメッセージの詳細とポリシーの割り当てを確認することで、原因を特定できる

## 補足：Azure CLI でのデプロイ

ポータルを使わずに、Azure CLI でも同様の ZIP デプロイができます。

```powershell
az login
az webapp deploy --resource-group PI52A-04-TEST01 --name pi52a-04-test --src-path site.zip --type zip
```

## 参考

- [Region restriction policy preventing deployment in Azure for Students（Microsoft Q&A）](https://learn.microsoft.com/answers/a/12297582)
- [Azure for Students subscription cannot deploy any Azure resources due to RequestDisallowedByAzure policy（Microsoft Q&A）](https://learn.microsoft.com/answers/a/12873397)
