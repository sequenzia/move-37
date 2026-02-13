---
title: "Mixture-of-Recursions: Learning Dynamic Recursive Depths for Adaptive Token-Level Computation"
source: https://arxiv.org/abs/2507.10524
created: 2025-11-10
description: "Abstract page for arXiv paper 2507.10524: Mixture-of-Recursions: Learning Dynamic Recursive Depths for Adaptive Token-Level Computation"
tags:
  - ML
  - Deep-Learning
  - MoE
---
# Mixture-of-Recursions: Learning Dynamic Recursive Depths for Adaptive Token-Level Computation
---
[*source*](https://arxiv.org/abs/2507.10524)

\[Submitted on 14 Jul 2025 ([v1](https://arxiv.org/abs/2507.10524v1)), last revised 25 Oct 2025 (this version, v3)\]

[View PDF](https://arxiv.org/pdf/2507.10524) [HTML (experimental)](https://arxiv.org/html/2507.10524v3)

> Abstract:Scaling language models unlocks impressive capabilities, but the accompanying computational and memory demands make both training and deployment expensive. Existing efficiency efforts typically target either parameter sharing or adaptive computation, leaving open the question of how to attain both simultaneously. We introduce Mixture-of-Recursions (MoR), a unified framework that combines the two axes of efficiency inside a single Recursive Transformer. MoR reuses a shared stack of layers across recursion steps to achieve parameter efficiency, while lightweight routers enable adaptive token-level thinking by dynamically assigning different recursion depths to individual tokens. This allows MoR to focus quadratic attention computation only among tokens still active at a given recursion depth, further improving memory access efficiency by selectively caching only their key-value pairs. Beyond these core mechanisms, we also propose a KV sharing variant that reuses KV pairs from the first recursion, specifically designed to further decrease memory footprint. Across model scales ranging from 135M to 1.7B parameters, MoR forms a new Pareto frontier: at equal training FLOPs and smaller model sizes, it significantly lowers validation perplexity and improves few-shot accuracy, while delivering higher throughput compared with vanilla and existing recursive baselines. These gains demonstrate that MoR is an effective path towards large-model quality without incurring large-model cost.

| Comments: | 38 pages, 9 figures, 17 tables, codes at [this https URL](https://github.com/raymin0223/mixture_of_recursions) |
| --- | --- |
| Subjects: | Computation and Language (cs.CL); Machine Learning (cs.LG) |
| Cite as: | [arXiv:2507.10524](https://arxiv.org/abs/2507.10524) \[cs.CL\] |
|  | (or [arXiv:2507.10524v3](https://arxiv.org/abs/2507.10524v3) \[cs.CL\] for this version) |
|  | [https://doi.org/10.48550/arXiv.2507.10524](https://doi.org/10.48550/arXiv.2507.10524)  arXiv-issued DOI via DataCite |

## Submission history

From: Sangmin Bae \[[view email](https://arxiv.org/show-email/8d395de3/2507.10524)\]  
**[\[v1\]](https://arxiv.org/abs/2507.10524v1)** Mon, 14 Jul 2025 17:49:00 UTC (705 KB)  
**[\[v2\]](https://arxiv.org/abs/2507.10524v2)** Mon, 21 Jul 2025 07:45:14 UTC (697 KB)  
**\[v3\]** Sat, 25 Oct 2025 14:12:56 UTC (700 KB)  

## Bibliographic and Citation Tools

Bibliographic Explorer *([What is the Explorer?](https://info.arxiv.org/labs/showcase.html#arxiv-bibliographic-explorer))*

Connected Papers *([What is Connected Papers?](https://www.connectedpapers.com/about))*

Litmaps *([What is Litmaps?](https://www.litmaps.co/))*

scite Smart Citations *([What are Smart Citations?](https://www.scite.ai/))*

## Code, Data and Media Associated with this Article

alphaXiv *([What is alphaXiv?](https://alphaxiv.org/))*

CatalyzeX Code Finder for Papers *([What is CatalyzeX?](https://www.catalyzex.com/))*

DagsHub *([What is DagsHub?](https://dagshub.com/))*

Gotit.pub *([What is GotitPub?](http://gotit.pub/faq))*

Hugging Face *([What is Huggingface?](https://huggingface.co/huggingface))*

Papers with Code *([What is Papers with Code?](https://paperswithcode.com/))*

ScienceCast *([What is ScienceCast?](https://sciencecast.org/welcome))*

## Demos

Replicate *([What is Replicate?](https://replicate.com/docs/arxiv/about))*

Hugging Face Spaces *([What is Spaces?](https://huggingface.co/docs/hub/spaces))*

TXYZ.AI *([What is TXYZ.AI?](https://txyz.ai/))*

## arXivLabs: experimental projects with community collaborators

arXivLabs is a framework that allows collaborators to develop and share new arXiv features directly on our website.

Both individuals and organizations that work with arXivLabs have embraced and accepted our values of openness, community, excellence, and user data privacy. arXiv is committed to these values and only works with partners that adhere to them.

Have an idea for a project that will add value for arXiv's community? [**Learn more about arXivLabs**](https://info.arxiv.org/labs/index.html).

[Which authors of this paper are endorsers?](https://arxiv.org/auth/show-endorsers/2507.10524) | [Disable MathJax](https://arxiv.org/abs/) ([What is MathJax?](https://info.arxiv.org/help/mathjax.html))