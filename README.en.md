# Static Site ZIP Deploy to Azure App Service

[日本語](README.md) | **English** | [中文](README.zh-CN.md)

A record of deploying a static HTML/CSS website to Azure App Service with a ZIP file in a class at HAL Tokyo.
It also covers the cause of, and fix for, the Azure for Students region-restriction error that several classmates hit during the class.

## Overview

| Item | Value |
| --- | --- |
| Subscription | Azure for Students |
| Service | Azure App Service (Web App) |
| Region | Japan East |
| OS | Windows |
| App Service plan | B1 |
| Runtime stack | Node (~24) |
| Deployment method | Kudu Zip Push Deploy |
| Date | October 26, 2026 |

## Directory structure

```
site/
├── index.html
├── about.html
├── style.css
└── images/
    └── photo.jpg
```

`index.html` and `about.html` share the same navigation (Home / About), styled by `style.css`.

## Deployment steps

### 1. Create the web app

I created a resource in the Azure portal with these settings:

- Resource group: `PI52A-04-TEST01`
- Web app: `pi52a-04-test`
- Publish: Code
- OS: Windows / Region: Japan East

### 2. Create the ZIP file

Select the contents of the `site/` folder (`index.html`, `about.html`, `style.css`, `images/`) and compress them into a ZIP.
Don't compress the folder itself; `index.html` must be at the root of the ZIP.

### 3. Open Kudu

In the Azure portal, go to "Development Tools" → "Advanced Tools" → "Go" to open the Kudu console at
`<app name>.scm.azurewebsites.net`.

### 4. Upload with Zip Push Deploy

Open "Tools" → "Zip Push Deploy" from Kudu's top menu and drag and drop the ZIP file onto the area at the bottom.
The ZIP is extracted to `/site/wwwroot` automatically.

The deployment log showed this sequence:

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

### 5. Check that it works

I opened the site from "Overview" → "Browse" (or the default domain) in the Azure portal and checked that:

- the top page heading and text are shown
- the image is shown
- navigation between Home and About works
- the CSS is applied

## Troubleshooting: region-restriction error

### Symptom

During the class, several classmates got this error when creating the web app:

```
RequestDisallowedByAzure
This policy defines the set of optimal available regions where resources can be deployed in the subscription.
```

- Japan East appears in the region list and can be selected
- but the deployment fails after clicking "Create"
- the resource group itself can be created in Japan East

### Cause

Azure for Students subscriptions have an Azure Policy assigned by Microsoft called
**Allowed resource deployment regions**.

- Deployable regions are usually limited to about five
- The set of allowed regions differs per subscription
- Students can't change this policy assignment

A resource group is just a "container" for resources, so it isn't subject to the region restriction;
the block happens when creating actual resources such as the web app or App Service plan.

### Checking the allowed regions

Azure portal → "Policy" → expand "Authoring" in the left menu → "Assignments"
→ "Allowed resource deployment regions" → "Parameters" tab

The regions under `Allowed locations` are the ones that subscription can use.
The error details (JSON) of a failed deployment also include the list of allowed regions.

### Fix

1. If failed resources remain, delete the whole resource group
2. Change the web app's "Region" to one on the allowed list (e.g. East Asia, Korea Central)
3. Create a new App Service plan instead of reusing an existing one (the plan is in the same region as the web app)

Even with a different region, the ZIP deployment steps afterwards are the same.

## What I learned

- On App Service (Windows), `index.html` in `/site/wwwroot` is served as the default document
- Kudu (the SCM site) shows the file layout and deployment history
- Zip Push Deploy extracts and deploys files with a simple drag and drop
- Azure Policy assigned to a subscription controls which resources and regions can be created
- Checking the error details and the policy assignments pinpoints the cause

## Note: deploying with the Azure CLI

The same ZIP deployment also works from the Azure CLI without the portal.

```powershell
az login
az webapp deploy --resource-group PI52A-04-TEST01 --name pi52a-04-test --src-path site.zip --type zip
```

## References

- [Region restriction policy preventing deployment in Azure for Students (Microsoft Q&A)](https://learn.microsoft.com/answers/a/12297582)
- [Azure for Students subscription cannot deploy any Azure resources due to RequestDisallowedByAzure policy (Microsoft Q&A)](https://learn.microsoft.com/answers/a/12873397)
