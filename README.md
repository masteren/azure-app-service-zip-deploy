# Azure App Service 静的サイト ZIP デプロイ

**日本語** | [English](README.en.md) | [中文](README.zh-CN.md)

HAL東京の授業で、HTML/CSS の静的サイトを Azure App Service（Windows / B1）に ZIP デプロイした記録。

## 手順

1. Azure ポータルで Web アプリを作成（公開モデル：コード）
2. `site/` の**中身**を ZIP にする（ZIP のルートに `index.html`）
3. 「高度なツール」から Kudu を開き、Tools → Zip Push Deploy に ZIP をドラッグ＆ドロップ
4. `/site/wwwroot` に展開されるので、サイトを開いて確認

CLI の場合：

```powershell
az login
az webapp deploy --resource-group <RG> --name <アプリ名> --src-path site.zip --type zip
```

## リージョン制限エラー（RequestDisallowedByAzure）

Azure for Students には「Allowed resource deployment regions」ポリシーがあり、使えるリージョンが 5 つ程度に制限される（サブスクリプションごとに異なる）。Japan East が選べても作成時に失敗することがある。

- 確認：ポリシー → 割り当て → Allowed resource deployment regions → パラメーター
- 対処：許可リスト内のリージョン（例：East Asia）を選び、App Service プランも新規作成する
