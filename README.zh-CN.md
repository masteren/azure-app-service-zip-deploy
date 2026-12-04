# 用 ZIP 把静态网站部署到 Azure App Service

[日本語](README.md) | [English](README.en.md) | **中文**

在 HAL 东京的课上，用 ZIP 把 HTML/CSS 静态网站部署到 Azure App Service 的记录。
同时整理了课上班里多人遇到的 Azure for Students 区域限制报错的原因和解决方法。

## 概要

| 项目 | 内容 |
| --- | --- |
| 订阅 | Azure for Students |
| 服务 | Azure App Service（Web 应用） |
| 区域 | Japan East |
| OS | Windows |
| App Service 计划 | B1 |
| 运行时堆栈 | Node（~24） |
| 部署方式 | Kudu 的 Zip Push Deploy |
| 作业日期 | 2026 年 10 月 26 日 |

## 目录结构

```
site/
├── index.html
├── about.html
├── style.css
└── images/
    └── photo.jpg
```

`index.html` 和 `about.html` 共用导航（Home / About），样式由 `style.css` 提供。

## 部署步骤

### 1. 创建 Web 应用

在 Azure 门户中按以下内容创建资源：

- 资源组：`PI52A-04-TEST01`
- Web 应用：`pi52a-04-test`
- 发布：代码
- OS：Windows / 区域：Japan East

### 2. 制作 ZIP 文件

选中 `site/` 文件夹里的内容（`index.html`、`about.html`、`style.css`、`images/`）压缩成 ZIP。
不要连文件夹一起压缩，要让 `index.html` 位于 ZIP 的根目录。

### 3. 打开 Kudu

在 Azure 门户点击「开发工具」→「高级工具」→「转到」，
会打开 `<应用名>.scm.azurewebsites.net` 的 Kudu 管理界面。

### 4. 用 Zip Push Deploy 上传

打开 Kudu 顶部菜单的「Tools」→「Zip Push Deploy」，把 ZIP 文件拖放到页面下方的区域。
ZIP 会自动解压到 `/site/wwwroot`。

部署日志中能看到以下流程：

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

### 5. 确认运行

从 Azure 门户的「概述」→「浏览」（或默认域名）打开网站，确认了以下几点：

- 首页的标题和正文能显示
- 图片能显示
- Home / About 之间能跳转
- CSS 已生效

## 故障排查：区域限制报错

### 现象

课上班里好几个人在创建 Web 应用时遇到以下错误：

```
RequestDisallowedByAzure
此策略规定了订阅中可以部署资源的最佳可用区域集合。
```

- 区域选项里有 Japan East，也能选中
- 但点击「创建」后，在部署阶段失败
- 资源组可以在 Japan East 创建

### 原因

Azure for Students 订阅被微软分配了一条名为
**Allowed resource deployment regions（允许的资源部署区域）** 的 Azure Policy。

- 可部署的区域通常被限制在 5 个左右
- 允许的区域组合因订阅而异
- 学生无法修改这条策略分配

资源组只是装资源的「容器」，不受区域限制，
在创建 Web 应用、App Service 计划等实际资源时才会被拦截。

### 确认允许的区域

Azure 门户 →「策略」→ 展开左侧菜单的「创作」→「分配」
→「Allowed resource deployment regions」→「参数」标签页

`Allowed locations` 中显示的就是该订阅可用的区域。
部署失败时的错误详情（JSON）里也包含允许区域的列表。

### 解决

1. 如果留有失败的资源，连同资源组一起删除
2. 把 Web 应用的「区域」改成允许列表里的区域（例如 East Asia、Korea Central）
3. App Service 计划不要沿用已有的，选择「新建」（计划会和 Web 应用在同一区域）

即使换了区域，之后的 ZIP 部署步骤也一样。

## 学到的东西

- App Service（Windows）会把 `/site/wwwroot` 下的 `index.html` 作为默认文档提供
- 在 Kudu（SCM 站点）可以查看文件结构和部署历史
- 用 Zip Push Deploy，只需拖放就能解压并部署文件
- 分配给订阅的 Azure Policy 控制着能创建哪些资源、使用哪些区域
- 通过查看错误详情和策略分配，可以定位原因

## 补充：用 Azure CLI 部署

不用门户，也可以用 Azure CLI 进行同样的 ZIP 部署。

```powershell
az login
az webapp deploy --resource-group PI52A-04-TEST01 --name pi52a-04-test --src-path site.zip --type zip
```

## 参考

- [Region restriction policy preventing deployment in Azure for Students（Microsoft Q&A）](https://learn.microsoft.com/answers/a/12297582)
- [Azure for Students subscription cannot deploy any Azure resources due to RequestDisallowedByAzure policy（Microsoft Q&A）](https://learn.microsoft.com/answers/a/12873397)
