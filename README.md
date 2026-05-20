# Numerical Verification for Stable Capillary Cones

Mathematica code accompanying the paper

> **Regularity of stable capillary minimal hypersurfaces**  
> Gaoming Wang & Xuwen Zhang

This repository contains a self-contained Mathematica script (`verification.nb`) that independently verifies every numerical claim made in the *Stable minimal capillary cones* section of the paper, for dimensions $n = 4, 5, 6$.

---

## What is verified

For each dimension $n \in \{4, 5, 6\}$ the script checks the following seven items and prints `True` for each:

| Step | Claim |
|------|-------|
| 1 | The critical point $s_n$ equals the stated value ($-\tfrac{1}{2},\,-\tfrac{2}{7},\,-\tfrac{11}{60}$) |
| 2 | The optimal bound $p_n = f_{\tilde n,q}(1,s_n,\ldots,s_n)$ matches the exact expression in the paper |
| 3 *(n = 6 only)* | The $(a,b)=(2,2)$ Lagrange discriminant is negative (no interior critical point), and the boundary value satisfies $\lvert f_{2,2,q}(1,1)\rvert \le p_6$ |
| 4 | The positivity condition $2\alpha - 1 + \tfrac{2}{n-1} - \alpha^2(q+1) > 0$ holds |
| 5 | The constraint inequality (eq:constrain) is strictly satisfied |
| 6 | The quantity $\mathfrak{M}_n = \mathfrak{M}(n,\alpha,\delta,q,p_n)$ equals the exact fraction stated in the paper ($\tfrac{18928}{18605}$, $\tfrac{264924}{2713295}$, $\tfrac{12002306544}{1858195670875}$) |
| 7 | Solving $\cos^2\theta/\sin^4\theta = \mathfrak{M}_n$ reproduces the contact-angle ranges $(51.654°, 128.346°)$, $(73.336°, 106.664°)$, $(85.420°, 94.580°)$ |

A compact summary table is printed at the end for easy comparison with the paper.

---

## Parameters

| $n$ | $\alpha$ | $\delta$ | $q$ | $p_n$ |
|-----|----------|----------|-----|-------|
| 4 | $14/33$ | $1/15$ | $1$ | $1/\sqrt{6}$ |
| 5 | $7/12$ | $4/19$ | $6/11$ | $65/(11\sqrt{66})$ |
| 6 | $6/11$ | $16/25$ | $43/391$ | $25432/(782\sqrt{1173})$ |

---

## How to run

Open `verification.nb` in Mathematica and run the entire script.

