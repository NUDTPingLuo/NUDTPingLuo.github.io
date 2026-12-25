---
permalink: /papers/federated-pde-survey/
lang: en
title: "Federated Learning Methods for Partial Differential Equations: A Survey of Sharing and Generalization"
excerpt: "Author preprint on federated learning for partial differential equations."
author_profile: true
---

# {{ page.title }}

Ping Luo, Jiahuan Wang, Ziqing Wen, Dongsheng Li, and Tao Sun

**Author preprint v3** · 2026-12-25

[Download the English PDF]({{ "/files/federated-pde-survey-v3.pdf" | relative_url }})

### Abstract

A few temperature measurements can help reconstruct a specimen's temperature field, predict the response of a new design, or estimate a material property. When laboratories train models for partial differential equations (PDEs) from locally held records, each task calls for different information from a partner. We survey how federated methods exchange that information and how experiments measure its value in field reconstruction, operator learning, and physical inference. We compare the observations, equations, and geometries available to each site with those available across all training sites. In an Allen–Cahn experiment, the gap between local and federated errors narrowed as each site's equation constraints covered the domain more evenly. In a thermal study, two sites attained nearly identical federated errors on new parts, yet the reduction from local training was over six times larger at one site. In wake inversion, finer spatial partitions brought one coefficient estimate within tolerance sooner and delayed the other. We relate these results to six sources of heterogeneity and propose tests for transfer to new sites and governing laws. Comparing local and shared models on the same cases reveals who benefits. Testing outside the combined training range shows how far that benefit extends.

### Previous versions

- [Author preprint v2 · 2026-12-25]({{ "/files/federated-pde-survey-v2.pdf" | relative_url }})
- [Author preprint v1 · 2026-12-23]({{ "/files/federated-pde-survey-v1.pdf" | relative_url }})
