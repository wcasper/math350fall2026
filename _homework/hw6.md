---
layout: post
title: Homework 6
permalink: /homework/hw6
---

### Directions
Solve the following problems and write up your solutions.  Your solutions should be provided in one of the following formats (in order of preference)
* typed up in $$\LaTeX$$ and submitted as a PDF on Canvas
* written legibly on blank paper, scanned into a PDF and then uploaded on Canvas
* written on ancient parchement with a quill and then flown to the instructor via owl post like in Harry Potter

If you go with the first strategy, you may wish to check out Overleaf which is a free and intuitive website for generating $$\LaTeX$$ documents online.
If you wish to use the second method and don't own a scanner at home, you can check out the numerous scanning apps available for smartphones.

You will be graded based on *completion* of all of the assigned problems, along with in-depth grading of *select* problems which will not be revealed until after the homework is graded.

**Remember:** Success in any math class is based on *practice*.  The assigned homework problems are the **bare minimum**.  You should strive to do as many problems as possible from the textbook.

**Note:** All sets will be subsets of $$\mathbb R$$ unless otherwise stated. The metric on $\mathbb R^n$ will be Euclidean unless otherwise stated.



## Problems

### Problem 1: **Integrating against a step function**.

Let $$p,q\in\mathbb R$$ and

$$u(x) = \left\lbrace \begin{array}{cc} p, & x < c\\ q, & x \geq c\end{array}\right.$$


Prove that if $$f: \mathbb R\rightarrow\mathbb R$$ is continuous at $$x = c$$, then for any real numbers $$a,b$$ with $$a < c < d$$, the function $$f$$ is integrable with respect to $$u$$ on $$[a,b]$$ and

$$\int_{a}^{b} f(x) du = (q-p)f(c).$$


### Problem 2: **Simultaneous discontinuities**. Prove that if $$a < c < b$$ and both $$f:\mathbb R\rightarrow\mathbb R$$ and $$u:\mathbb R\rightarrow\mathbb R$$ have jump discontinuities at $$x=c$$, then $$f$$ is NOT integrable with respect to $u$ on $$[a,b]$$.


### Problem 3: **Infinitely many discontinuities**. It's possible for a function with countably infinitely many discontinuities to be Riemann integrable or not Riemann integrable.

 - (a) Let

$$f(x) = \left\lbrace\begin{array}{cc}0 & x\in\mathbb Q\\ 1 & x\notin\mathbb Q\end{array}\right.$$

Show that $$f(x)$$ is NOT Riemann integrable on $$[0,1]$$.

 - (b) Let $$B = \{\frac{1}{n}: n\in\mathbb N\}$$ and define

$$g(x) = \left\lbrace\begin{array}{cc}0 & x\in\mathbb B\\ 1 & x\notin\mathbb B\end{array}\right.$$

Show that $$g(x)$$ is Riemann integrable on $$[a,b]$$.

### Problem 4: **Upper Stieltjes integrals**.

Let $$f,g: [a,b]\rightarrow\mathbb R$$ be bounded and $$\alpha: [a,b]\rightarrow \mathbb R$$ be strictly increasing.

Prove that the upper and lower Stieltjes integrals satisfy the following

 - (a)  If $$a < c < b$$ then

$$\overline{\int_a^b} fd\alpha  = \overline{\int_a^c} fd\alpha + \overline{\int_c^b} fd\alpha$$

 - (b)

$$\overline{\int_a^b} (f + g) d\alpha  \leq \overline{\int_a^b} fd\alpha + \overline{\int_a^b} gd\alpha$$

### Problem 5: **Comparison Theorem**.

Suppose that $$f$$ and $$g$$ are Riemann integrable with respect to $$\alpha$$ on $$[a,b]$$ and $$f(x)\leq g(x)$$ for all $$x\in[a,b]$$.  

 - (a) Prove that if $$\alpha(x)$$ is strictly increasing on $$[a,b]$$ then

$$\int_a^b f d\alpha \leq \int_a^b g d\alpha.$$

 - (b) Give an example, showing that the statement can be false if $$\alpha$$ is not increasing.

