# cross-repo-issue-policy

> 跨代码库问题规范处理与访问隔离 · 本仓库为唯一操作目标

## 范围声明

- 本仓库是本次操作的**唯一**仓库，禁止读取、写入、克隆、推送任何其他代码库。
- 与其他代码库的交互仅允许通过**公开文档链接引用**，不得拉取代码、不得调用其 API、不得配置跨库 webhook。
- GitHub Pages 仅部署本仓库 `/docs` 目录内的静态资源，不引用外部仓库资源。

## 内容

| 路径 | 说明 |
| --- | --- |
| `ISSUE_POLICY.md` | 跨代码库问题规范处理正文 |
| `.github/ISSUE_TEMPLATE/cross-repo-issue.md` | 规范化问题模板 |
| `docs/index.html` | Pages 部署入口（规范可视化页面） |
| `docs/policy.md` | Pages 内规范副本 |

## Pages

Source: Deploy from a branch → `main` / `/docs`，由本仓库 API 配置，仅使用本仓库文件。
