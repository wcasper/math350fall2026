---
layout: page
title: Practice Final
permalink: /exams/practice-final
---

Solve each of the following problems.
If the problem asks for a proof, be sure to carefully justify your work, including any theorems from class.

Note: you may NOT use a theorem or result from class to prove something when it makes the problem entirely trivial.  If you are unsure whether a particular theorem or result is allowed, just ask!

## Problem 1

Prove that the positive integers are not bounded above using first principles (ie. axioms of the reals).
Do not use the Archimedian Principle.

## Problem 2

Let $$(S,d_S)$$ and $$(T,d_T)$$ be metric spaces and suppose $$f: S\rightarrow T$$ is continuous.

* (a) Prove that if $$K\subseteq S$$ is compact, then $$f(K)$$ is compact.
* (b) Prove that if $$S$$ is compact, then for every closed set $$C\subseteq S$$ the image $$f(C)$$ is closed.
* (c) Give an example of a non-compact $$S$$ and closed subset $$C\subseteq S$$ with $$f(C)$$ not closed.

## Problem 3

Let $$f(x) = 2x$$ and

$$\alpha(x) = 
\left\lbrace\begin{array}{cc}
x-1 & 0 \leq x < 1/2\\
x+1 & 1/2 \leq x \leq 1\\
\end{array}\right.$$

Show that $$f$$ is integrable with respect to $$\alpha$$ on $$[0,1]$$ and calculate the Riemann-Stieltjes integral $$\int_0^1fd\alpha.$$
Carefully justify all steps.  Do NOT use the Fundamental Theorem of Calculus.

**Hint:**  You can rewrite $$\alpha(x) = x + u(x)$$ where here

$$u(x) = 
\left\lbrace\begin{array}{cc}
-1 & 0 \leq x < 1/2\\
1 & 1/2 \leq x \leq 1\\
\end{array}\right.$$

Then by linearity 

$$\int_0^1 fd\alpha = \int_0^1 f dx + \int_0^1 f du$$.

## Problem 4

Let $$(M,d)$$ be a metric space, and suppose that there is a sequence $$\{x_n\}$$ of elements of $$M$$ and a value $$L$$ in $$M$$ with the following property.
* Every subsequence of $$\{x_n\}$$ has a further subsequence which converges to $$L$$.
Prove that $$\{x_n\}$$ must converge to $$L$$.

## Problem 5

For each of the following choices of $$S$$ and $$T$$, give an example of a continuous, surjective function $$f: S\rightarrow T$$ or explain why no such example exists.
Note all metrics are Euclidean.

* (a) $$S = (0,1)$$ and $$T=(0,1]$$
* (b) $$S = (0,1)$$ and $$T=(0,1)\cup(1,2)$$
* (c) $$S = [0,1]\cup [2,3]$$ and $$T = \{0,1\}$$
* (d) $$S = \mathbb{R}$$ and $$T = \mathbb{Q}$$
* (e) $$S = [0,1]\times [0,1]\subseteq \mathbb{R}^2$$ and $$T = (0,1)\times (0,1)\subseteq\mathbb R^2$$


## Problem 6

Suppose that $$f$$ is a real-valued function on $$\mathbb{R}$$ which is twice differentiable at $$x=c$$.
Define a new function

$$g(x) = \left\lbrace\begin{array}{cc}
\frac{f(x)-f(c)}{x-c}, & x\neq c\\
f'(c), & x = c\\
\end{array}\right.$$

Show that $$g$$ is differentiable at $$x=c$$ and that $$g'(c) = \frac{1}{2}f''(c)$$.
Do not use any theorems not covered in class.

## Problem 7

* (a) State the Mean Value Theorem
* (b) State the Intermediate Value Theorem
* (c) Prove that the polynomial $$x^{2023} + x^{15} + 3x^5 + 2x - 6$$ has exactly one real root, and that this root must lie in the interval $$(0,1)$$.


## Problem 8

For each of the following series, determine whether it converges absolutely, converges conditionally, or diverges. Carefully justify your answers, stating which convergence tests you are using and verifying their hypotheses.

* (a) $$\displaystyle\sum_{n=1}^{\infty}\frac{(-1)^n}{\sqrt{n}+1}$$

* (b) $$\displaystyle\sum_{n=1}^{\infty}\frac{n^3}{2^n}$$

* (c) $$\displaystyle\sum_{n=1}^{\infty}\frac{1}{n+\sqrt{n}}$$

* (d) $$\displaystyle\sum_{n=1}^{\infty}\left(\frac{3n+1}{4n+2}\right)^n$$


## Problem 9

Let $$(S,d_S)$$ and $$(T,d_T)$$ be metric spaces.

* (a) Write down the definition of a function $$f:S\rightarrow T$$ being uniformly continuous.

* (b) Prove that if $$S$$ is compact and $$f:S\rightarrow T$$ is continuous, then $$f$$ is uniformly continuous.

* (c) Give an example of a continuous function $$f:\mathbb{R}\rightarrow\mathbb{R}$$ which is not uniformly continuous. Carefully prove that your example is not uniformly continuous.

* (d) Prove that the function $$f:[0,\infty)\rightarrow[0,\infty)$$ defined by $$f(x)=\sqrt{x}$$ is uniformly continuous, even though its domain is not compact.





