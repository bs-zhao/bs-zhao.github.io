# Bingsong (Benson) Zhao — Personal Academic Website

Public website: https://bs-zhao.github.io/

## 当前开发方向：极简单页版

`main` 是唯一的日常开发分支。当前只发布一个页面 `index.html`，保持原有白底、深灰正文、低调蓝色链接的风格，不设置多页面导航，不添加尚未确定的栏目。后续根据明确需求逐步补充内容。

首页顺序：
1. 个人照片、姓名、OSU 博士生身份。
2. 关键词：Decision Making · Individual Differences · Computational Modeling · Machine Learning · Brain。
3. 已确认的个人学术与联系账号链接。
4. Current Research Topics：每个主题一个标题、一小段介绍和一张科研概念图，保留此前确定的四个主题及英文原文：
   - Moderational Learning: Data-Driven Discovery of Individual Differences and Computational Models
   - Comparing Computational Models, Experimental Designs, and Individuals in Latent Space
   - Computational Modeling of Decision-Making, Learning, and Information Search
   - Agent-Based Modeling of Group Decision-Making

暂不发布原有 CV 临时页面、Research、Publications、Projects、Resources 或独立 Demo 页面。正式 CV PDF 和 X 账号等内容确认后再添加，避免无效链接。

## 历史版本（不再修改）

此前的完整多页面网站已封存在 [archive/full-website-2026-12-05](https://github.com/bs-zhao/bs-zhao.github.io/tree/archive/full-website-2026-12-05)，固定历史提交为 `30a26c80085a64f80327a1d369926f780de41a84`。其中完整保留所有原始页面、交互演示、资源和原有网站建设指南。请勿向历史分支提交新修改；需要复用内容时，从历史版本读取并在 main 上开发。

## 本地预览与部署

```bash
python -m http.server 8000
```

打开 http://localhost:8000/。GitHub Pages 使用 main / (root) 发布。所有网站资源均使用相对路径，除已有的公开个人照片和外部账号链接。

## 文件

- `index.html`: 唯一网页。
- `assets/style.css`: 单页样式。
- `assets/topic-*.svg`: 四个研究主题的概念图（非实验结果）。
- `.nojekyll`: 静态网站部署。
