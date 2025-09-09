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

Power iteration is designed to estimate the eigenvalue with the largest magnitude of a matrix.
It starts with a random initial vector $b_0$, and iteratively computes

$$ b_k = \frac{A b_{k-1}}{\| A b_{k-1}\|_2} 
\quad \text{and} \quad
\mu_k = b_k^\top A b_k. $$

The sequence $$(\mu_k)$$ converges to the eigenvalue of $$A$$ with the largest magnitude.

We can apply power iteration to $$A = W^\top W$$ in order to find the spectral norm of $$W$$,
which is equal to the Lipschitz constant of the linear map $$x \mapsto Wx$$.


## 🐢 Why Convergence Can Be Slow
First, the power method converges to the true spectral norm **only if** 
the initial vector $$b_0$$ has a non-zero component in the direction of the 
dominant singular vector. However, as long as we initialize $$b_0$$ randomly
(and not e.g. use the value obtained during training), this should not be a problem in practice.

The convergence rate on the other hand depends on the **spectral gap** of $$A$$.
It is defined as $$\lambda_1 \ / \ \lambda_2$$,
the ratio between the largest and second-largest singular values.  
If this gap is small (i.e., the top singular values are close), convergence slows dramatically.
In worst-case scenarios, requiring hundreds or even thousands of iterations for a 
precise estimate.

Unfortunately, for trained Lipschitz networks we believe there is a high chance for 
worst-case scenarios to occur, since the networks are optimized ``against´´ power iteration.
As a result, we might underestimate the Lipschitz constant of our networks, 
leading the false guarantees of robustness.

However, not all hope is lost. For Lipschitz networks, we do not actually need 
he power method to converge exactly to the true Lipschitz constant. 
It is sufficient to ensure that the estimate is **within a small margin**.
This tolerance still allows us to make meaningful robustness guarantees,
by accounting for the potential estimation error in our bounds.

## Lower bound on worst case.
In order to better understand how power iteration behaves in the worst case,
we will construct a matrix in this section that power iteration struggles with.


*To be continued soon*



