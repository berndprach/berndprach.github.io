---
title: 'How many Power Iteration Steps do 1-Lipschitz networks need?'
date: 2025-08-27
permalink: /blog-posts/2025/09/PowerIteration/
excerpt: '
	Power iteration is a widely used algorithm for constructing 1-Lipschitz layers.
	In this blog post we explore many steps are required to obtain reliable guarantees. 
	The takeaway? Far more than expected.
	<img src="/images/star_plot_line.png" alt="Radar plot of results" width="1200"/>'
tags:
  - 1-Lipschitz
  - Power Iteration
---


Power iteration is a widely used algorithm for constructing 1-Lipschitz neural networks. 
It's a simple way of computing the Lipschitz constant of any linear layer.
However, there is one problem with the approach:
Instead of the upper bound to the Lipschitz constant we want, at every step it only gives us a lower bound instead.
Therefore, is is crucial to ensure Power Iteration is run to convergence so that we can have some trust in the
guarantees.

In this blog post we want to evaluate what "to convergence" means in the context of 1-Lipschitz networks.
In particular we are interested in the number of steps required for useful guarantees.

Let's start with the main result first: We might require a lot of steps. 
Below we show a plot 






