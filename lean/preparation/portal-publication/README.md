# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Bourin–Lee Question 2.6 on the optimal symmetric norm bound

## Original statement

    Call a real number $c$ admissible if the following inequality holds for every pair of positive integers $n,m$, every family $X_1,\ldots,X_m\in M_n(\mathbb C)$, and every symmetric norm $\|\cdot\|$ on $M_n(\mathbb C)$.
    
    $$
    \left\|\left|\sum_{k=1}^{m}X_k\right|_{\mathrm{sym}}\right\| \le c\,\left\|\sum_{k=1}^{m}|X_k|_{\mathrm{sym}}\right\|.
    $$
    
    Is $\sqrt{2}$ the smallest admissible value? Corollary 2.5 shows that $\sqrt{2}$ is admissible.

## Source or original work

    Jean-Christophe Bourin and Eun-Young Lee, Triangle inequalities for the operator symmetric modulus, arXiv:2602.19607v1 (23 February 2026). §2, Question 2.6, printed and PDF p. 4, specifically the part about Corollary 2.5 on the same page.

## Definitions and assumptions

    For $X\in M_n(\mathbb C)$, $X^*$ is the conjugate transpose and $|X|=(X^*X)^{1/2}$ uses the positive semidefinite square root. Its symmetric modulus is $|X|_{\mathrm{sym}}=(|X|+|X^*|)/2$. A symmetric norm is a norm satisfying $\|UXV\|=\|X\|$ for every $X\in M_n(\mathbb C)$ and all unitary matrices $U,V\in M_n(\mathbb C)$.

## Source attribution

Authors: Jean-Christophe Bourin, Eun-Young Lee

Location: §2, Question 2.6, printed and PDF p. 4, specifically the part about Corollary 2.5 on the same page.

Jean-Christophe Bourin and Eun-Young Lee prove the uniform upper bound in Corollary 2.5 and ask whether it is optimal in Question 2.6. Teng Zhang proves sharpness in Theorem 2.5 of his subsequent paper with two real matrices of size three and the operator norm. The same matrices are valid over the complex numbers.

Previous manuscript commit: `354354ca1a1cec4b07b245b3365f9f07a5e7d2ab`

## 中文题面

设 $c$ 为实数。如果对任意正整数 $n,m$、任意矩阵族 $X_1,\ldots,X_m\in M_n(\mathbb C)$ 以及 $M_n(\mathbb C)$ 上的任意对称范数 $\|\cdot\|$，下列不等式都成立，就称 $c$ 为可取常数。

$$
\left\|\left|\sum_{k=1}^{m}X_k\right|_{\mathrm{sym}}\right\| \le c\,\left\|\sum_{k=1}^{m}|X_k|_{\mathrm{sym}}\right\|.
$$

$\sqrt{2}$ 是否为最小的可取常数？推论 2.5 已证明 $\sqrt{2}$ 可取。
