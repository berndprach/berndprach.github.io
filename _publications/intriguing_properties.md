---
title: "Intriguing Properties of Robust Classification"
collection: publications
permalink: /publication/IntriguingProperties
excerpt: 'Despite plenty of research in the last 10 years, we have made limited progress
	towards generating robust machine learning models. Therefore, in this paper we
	explore the question of whether current datasets are large enough to train
	robust image classifiers.'
date: 2025-06-11
venue: 'CVPR-workshops'
paperurl: 'https://openaccess.thecvf.com/content/CVPR2025W/CV2/papers/Prach_Intriguing_Properties_of_Robust_Classification_CVPRW_2025_paper.pdf'
---

Despite plenty of research in the last 10 years, we have made limited progress
towards generating robust machine learning models. Therefore, in this paper we
explore the question, *&ldquo;Are current computer vision datasets are large enough 
to allow training robust image classifiers?&rdquo;*


## 🔍 What's the Issue?
Most computer vision models can be fooled by tiny perturbations of the input images. 
Robust models solve this issue, however, their performance is often far below that 
of non-robust models. Recent work shows that this performance gap can be closed by
using additional data.

## 📊 What We Found
- **Theoretical Insights**: We first show that, in certain settings, 
enforcing robustness can require a huge amount of additional training data.
- **Empirical Results**: On CIFAR-10, doubling the amount of consistently increases 
the performance by about **7%**. 
- **Non-robust Features**: We find tiny-magnitude directions that are sufficient for 
training very accurate models, whilst being useless for robust classification. 

## 🤔 Why It Matters
Plenty of research has been done on improving the performance of robust classifiers,
but we have made limited progress. We believe that knowing whether the task can
be solved with the available data is crucial for directing future research efforts.


## 🔗 Links:
- 📜 [Paper](https://openaccess.thecvf.com/content/CVPR2025W/CV2/papers/Prach_Intriguing_Properties_of_Robust_Classification_CVPRW_2025_paper.pdf)
- 💾 [Code](https://github.com/berndprach/IntriguingProperties)


