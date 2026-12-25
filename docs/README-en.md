# Ping Luo's academic homepage

[English homepage](https://nudtpingluo.github.io/en/) · [中文主页](https://nudtpingluo.github.io/) · [中文 README](../README.md)

This repository hosts both language versions of Ping Luo’s academic homepage. The pages share the same site layout and publication files.

## Preprint

**Federated Learning Methods for Partial Differential Equations: A Survey of Sharing and Generalization**

Ping Luo, Jiahuan Wang, Ziqing Wen, Dongsheng Li, and Tao Sun · Author preprint v2 · 2026-12-25

[Paper page and abstract](https://nudtpingluo.github.io/papers/federated-pde-survey/) · [English PDF](https://nudtpingluo.github.io/files/federated-pde-survey-v2.pdf)

This repository hosts the paper page and PDF linked from both homepages.

## Local preview

Install Ruby and Bundler, then run `bundle install` and `bundle exec jekyll serve --livereload` from the repository root. Open the [local preview](http://localhost:4000/). Edit [`_pages/about.md`](../_pages/about.md) for the Chinese homepage and [`_pages/about-en.md`](../_pages/about-en.md) for the English homepage. Both pages include the [same survey entry](../_includes/federated-pde-survey.html).

The site is deployed through GitHub Pages and uses RayeRen's [AcadHomepage](https://github.com/RayeRen/acad-homepage.github.io) theme.
