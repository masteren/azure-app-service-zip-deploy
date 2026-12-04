# Static Site ZIP Deploy to Azure App Service

[日本語](README.md) | **English** | [中文](README.zh-CN.md)

A class record (HAL Tokyo) of deploying a static HTML/CSS site to Azure App Service (Windows / B1) with a ZIP file.

## Steps

1. Create a web app in the Azure portal (Publish: Code)
2. ZIP the **contents** of `site/` (`index.html` at the ZIP root)
3. Open Kudu from "Advanced Tools" and drag the ZIP onto Tools → Zip Push Deploy
4. It is extracted to `/site/wwwroot`; open the site to check

With the CLI:

```powershell
az login
az webapp deploy --resource-group <RG> --name <app name> --src-path site.zip --type zip
```

## Region-restriction error (RequestDisallowedByAzure)

Azure for Students has an "Allowed resource deployment regions" policy that limits you to about five regions (different per subscription). Creating a resource can fail even if Japan East is selectable.

- Check: Policy → Assignments → Allowed resource deployment regions → Parameters
- Fix: pick an allowed region (e.g. East Asia) and create a new App Service plan too
