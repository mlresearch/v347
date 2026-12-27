---
title: Learning Task-Conditioned Policies with Natural Language and Graph Embeddings
  of Formal Specifications
abstract: Recent advances in pretrained foundation models have popularized natural
  language as an instruction modality in Task-Conditioned Reinforcement Learning (TC-RL).
  While the expressiveness and intuitiveness of natural language make it an appealing
  medium for task specification, its inherent ambiguity and lack of operational semantics
  pose challenges in domains requiring assurances. To this end, graph embeddings of
  formal specifications have been proposed as a complementary medium to natural language
  embeddings. However, an experimental evaluation of these instruction modalities
  has been lacking in the literature. In this work, we present an empirical comparison
  of natural language and graph embeddings of formal specifications for TC-RL. Specifically,
  we learn policies conditioning on RAD Embeddings, pretrained graph embeddings of
  formal specifications, and their corresponding language instruction embeddings,
  obtained from a popular foundation model in the literature, and analyze their performances.
  To ensure a fair comparison, we introduce a new method that translates tasks given
  as automata into language instructions and use it to generate task sets for training
  and testing. Our evaluation shows that RAD Embeddings enable optimal TC-RL, whereas
  language instruction embeddings suffer from sample inefficiency. Importantly, we
  show that using these modalities together recovers optimal performance. Our results
  highlight that RAD Embeddings provide an effective inductive bias for downstream
  control policies and that they can be combined with other instruction modalities
  to improve sample efficiency.
layout: inproceedings
series: Proceedings of Machine Learning Research
publisher: PMLR
issn: 2640-3498
id: yalcinkaya26a
month: 0
tex_title: Learning Task-Conditioned Policies with Natural Language and Graph Embeddings
  of Formal Specifications
firstpage: 1
lastpage: 16
page: 1-16
order: 1
cycles: false
bibtex_author: Yalcinkaya, Beyazit and Vazquez-Chanlatte, Marcell and Seshia, Sanjit
  A.
author:
- given: Beyazit
  family: Yalcinkaya
- given: Marcell
  family: Vazquez-Chanlatte
- given: Sanjit A.
  family: Seshia
date: 2026-12-27
address:
container-title: Proceedings of the 3rd International Conference on Neuro-Symbolic
  Systems
volume: '347'
genre: inproceedings
issued:
  date-parts:
  - 2026
  - 12
  - 27
pdf: https://raw.githubusercontent.com/mlresearch/v347/main/assets/yalcinkaya26a/yalcinkaya26a.pdf
extras: []
# Format based on Martin Fenner's citeproc: https://blog.front-matter.io/posts/citeproc-yaml-for-bibliographies/
---
