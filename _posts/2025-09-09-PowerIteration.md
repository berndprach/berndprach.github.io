---
title: 'How Many Power Iteration Steps do 1-Lipschitz Networks Need?'
date: 2025-09-09
permalink: /blog-posts/2025/09/PowerIteration/
excerpt: '
	Power iteration is a widely used algorithm for constructing 1-Lipschitz layers.
	In this blog post we explore many steps are required to obtain reliable guarantees. 
	The takeaway? Far more than expected.
	<img src="/images/power_iteration/main.png" alt="Power Iteration Convergence" width="1000"/>'
tags:
  - 1-Lipschitz
  - Power Iteration
---


Power iteration is a widely used algorithm for constructing 1-Lipschitz neural networks. 
It's a simple and efficient way to estimate the Lipschitz constant of any linear layer.
However, there’s a subtle but important issue:
At each step, power iteration provides a **lower bound** on the spectral norm, and not the upper bound we actually need. 
This means that unless the algorithm is run to convergence, the guarantees we rely on may be misleading.

In this blog post we investigate what "to convergence" really means in the context of 1-Lipschitz networks. 
Specifically, we ask:
**How many power iteration steps are required to obtain reliable guarantees?**


# 💥 The Main Result
Let's start with the main result first: We might require a lot of steps.

Below is a plot showing the number of power iteration steps on the x-axis 
and the estimated Lipschitz constant on the y-axis for a typical 1-Lipschitz architecture
with worst-case weights.
As the plot reveals, for the first thousand steps, 
power iteration **underestimates** the Lipschitz constant by more than 10%

<img src="/images/power_iteration/main.png" alt="Power Iteration Convergence" width="1000"/>'


# 🧮 The Math
*To be continued soon*