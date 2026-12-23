---
permalink: /papers/federated-pde-survey/
lang: en
title: "Federated Learning Methods for Partial Differential Equations: A Survey of Sharing and Generalization"
excerpt: "Author preprint on federated learning for partial differential equations."
author_profile: true
---

# {{ page.title }}

Ping Luo, Jiahuan Wang, Ziqing Wen, Dongsheng Li, and Tao Sun

**Author preprint v1** · 2026-12-23

[Download the English PDF]({{ "/files/federated-pde-survey-v1.pdf" | relative_url }})

### Abstract

Measurements of a physical field often come from several sites, each of which observes only part of the system or operates it under different conditions. Federated learning allows these sites to train models for partial differential equations (PDEs) while retaining their records locally. What a model can learn from another site depends on whether the sites observe one solution, sample a family of solutions, or seek the physics that generated their observations. We survey methods for these three problems, tracing how they represent local data, which quantities they exchange, and how published experiments measure the benefit of collaboration. For field reconstruction, we compare federated predictors with numerical methods that couple neighboring solutions through interface conditions. For operator learning, we examine how shared output bases accommodate different input sensors and how geometry encoders handle irregular domains. For inverse problems, we distinguish fitting coefficients in a prescribed equation from selecting terms across experiments. Across these studies, complementary observations can improve extrapolation within a field, whereas transfer to new inputs depends on the collective coverage of the training sites. We use six sources of heterogeneity to relate these findings to benchmark design and illustrate how the allocation of training examples affects prediction in a cylinder wake.
