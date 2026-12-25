# 罗平的学术主页

[中文主页](https://nudtpingluo.github.io/) · [English homepage](https://nudtpingluo.github.io/en/) · [English README](docs/README-en.md)

本仓库维护罗平的中英文个人学术主页，收录研究方向、论文、专利及学术活动。两种语言共用站点模板和论文资源。

## 预印本

**Federated Learning Methods for Partial Differential Equations: A Survey of Sharing and Generalization**

Ping Luo, Jiahuan Wang, Ziqing Wen, Dongsheng Li, and Tao Sun · 作者预印本 v3 · 2026-12-25

[论文页面与摘要](https://nudtpingluo.github.io/papers/federated-pde-survey/) · [英文 PDF](https://nudtpingluo.github.io/files/federated-pde-survey-v3.pdf)

预印本的论文页面与 PDF 由本仓库维护，中英文主页共用这两个链接。

## 本地预览

安装 Ruby 和 Bundler 后，在仓库根目录运行以下命令。

```sh
bundle install
bundle exec jekyll serve --livereload
```

在浏览器中打开 [本地预览](http://localhost:4000/)。中文正文位于 [`_pages/about.md`](_pages/about.md)，英文正文位于 [`_pages/about-en.md`](_pages/about-en.md)。综述条目由两页共用的 [`_includes/federated-pde-survey.html`](_includes/federated-pde-survey.html) 维护。站点配置位于 [`_config.yml`](_config.yml)。

站点使用 GitHub Pages 部署，基于 RayeRen 的 [AcadHomepage](https://github.com/RayeRen/acad-homepage.github.io) 模板。
