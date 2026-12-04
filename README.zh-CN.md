# 用 ZIP 把静态网站部署到 Azure App Service

[日本語](README.md) | [English](README.en.md) | **中文**

HAL 东京课上把 HTML/CSS 静态网站用 ZIP 部署到 Azure App Service（Windows / B1）的记录。

## 步骤

1. 在 Azure 门户创建 Web 应用（发布：代码）
2. 把 `site/` 里的**内容**压成 ZIP（`index.html` 在 ZIP 根目录）
3. 从「高级工具」打开 Kudu，把 ZIP 拖到 Tools → Zip Push Deploy
4. 会解压到 `/site/wwwroot`，打开网站确认

用 CLI：

```powershell
az login
az webapp deploy --resource-group <资源组> --name <应用名> --src-path site.zip --type zip
```

## 区域限制报错（RequestDisallowedByAzure）

Azure for Students 带有「Allowed resource deployment regions」策略，可用区域限制在 5 个左右（因订阅而异）。即使能选 Japan East，创建时也可能失败。

- 确认：策略 → 分配 → Allowed resource deployment regions → 参数
- 解决：选允许列表里的区域（例如 East Asia），App Service 计划也新建
