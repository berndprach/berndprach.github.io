---
title: "1-Lipschitz Layers Compared: Memory, Speed and Certifiable Robustness"
collection: publications
permalink: /publication/1LipschitzLayersCompared
excerpt: '
    A large scale comparison of methods of creating 1-Lipschitz convolutions, considering both 
    theoretical properties as well as experimental results.<br>
    <img src="/images/star_plot_line.png" alt="Radar plot of results" style="height:100px;width:auto;"/>
'
date: 2024-06-20
venue: 'CVPR'
paperurl: 'https://arxiv.org/pdf/2311.16833'
# citation: 'Prach, Bernd, Fabio Brau, Giorgio Buttazzo, and Christoph H. Lampert. "1-Lipschitz Layers Compared: Memory, Speed, and Certifiable Robustness." arXiv preprint arXiv:2311.16833 (2023).'
---

<meta property="og:image" content="https://berndprach.github.io/images/poster.png" />

<img src="/images/star_plot_line.png" alt="Radar plot of results" width="1200"/>


A large scale comparison of methods of creating 1-Lipschitz convolutions, considering both theoretical properties
as well as experimental results.


## Links:
- [Paper](https://openaccess.thecvf.com/content/CVPR2024/papers/Prach_1-Lipschitz_Layers_Compared_Memory_Speed_and_Certifiable_Robustness_CVPR_2024_paper.pdf)
- [ArXiv](https://arxiv.org/abs/2311.16833)
- [Video](https://www.youtube.com/watch?v=5l0kkrAMqDg)
- [Poster](https://drive.google.com/file/d/1774juF7XtxgJTUi8g0a8B8sH8AuSvRj7/view?usp=sharing)
- [Simplified Code](https://github.com/berndprach/OneLipschitzLayersCompared)
- [Original Code](https://github.com/berndprach/1LipschitzLayersCompared)
- [Blog Post](https://berndprach.github.io/blog-posts/2024/06/1-LipschitzLayersCompared)
- [Fabio's webpage](https://fabiobrau.github.io/)


## Poster preview:
<a href="https://drive.google.com/file/d/1774juF7XtxgJTUi8g0a8B8sH8AuSvRj7/view?usp=sharing">
  <img src="/images/poster.png" alt="Poster" width="1200"/>
</a>

## Abstract:
The robustness of neural networks against input perturbations with bounded magnitude represents a serious concern 
in the deployment of deep learning models in safety-critical systems. Recently, the scientific community has 
focused on enhancing certifiable robustness guarantees by crafting 1-Lipschitz neural networks that leverage 
Lipschitz bounded dense and convolutional layers. Different methods have been proposed in the literature to 
achieve this goal, however, comparing the performance of such methods is not straightforward, since different 
metrics can be relevant (e.g., training time, memory usage, accuracy, certifiable robustness) for different 
applications. Therefore, this work provides a thorough comparison between different methods, covering theoretical 
aspects such as computational complexity and memory requirements, as well as empirical measurements of time per 
epoch, required memory, accuracy and certifiable robust accuracy. The paper also provides some guidelines and 
recommendations to support the user in selecting the methods that work best depending on the available resources. 
We provide code at [github.com/berndprach/1LipschitzLayersCompared](https://github.com/berndprach/1LipschitzLayersCompared).

