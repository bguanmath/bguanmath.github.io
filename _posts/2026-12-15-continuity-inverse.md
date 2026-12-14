---
layout: single
title: "Continuity of Inverse Functions"
permalink: /posts/2026-12-15-continuity-inverse/
author_profile: true
last_modified_at: 2026-12-15
---

When preparing a calculus lecture, I came across a theorem concerning the continuity of inverse functions. Although the statement appears intuitively reasonable, a closer examination reveals that some essential assumptions are missing.

In this post, I present two counterexamples to the original statement, examine a correct formulation from Michael Spivak's *Calculus*, and discuss a more general result from Laczkovich and Sós's *Real Analysis*, in which the continuity of the original function is not required at all.

## 1. A Problematic Statement and Two Counterexamples

The theorem in the calculus textbook can be stated as follows:

> **Claim.** Suppose that $f$ has an inverse function $f^{-1}$. If $f$ is continuous at $a$, then $f^{-1}$ is continuous at $f(a)$.

Unfortunately, this statement is **FALSE** in general.

### Counterexample 1: A Boundary Point

Consider the function $f\colon [0,\infty)\to[-1,1)$ defined by

$$
f(x)=
\begin{cases}
x, & 0\leq x<1,\\[4pt]
-\dfrac{1}{x}, & x\geq 1.
\end{cases}
$$

Clearly, $f$ is bijective and hence has an inverse function. Moreover,

$$
\lim_{x\to 0^+}f(x)=0=f(0),
$$

so $f$ is continuous at $a=0$.

Its inverse is given by

$$
f^{-1}(y)=
\begin{cases}
-\dfrac{1}{y}, & -1\leq y<0,\\[4pt]
y, & 0\leq y<1.
\end{cases}
$$

However,

$$
\lim_{y\to 0^-}f^{-1}(y)=+\infty,
$$

whereas $f^{-1}(0)=0$. Therefore, $f^{-1}$ is not continuous at $f(0)=0$.

One might wonder whether this counterexample arises merely because $a=0$ is a boundary point of the domain. The following example shows that this is not the case.

### Counterexample 2: An Interior Point

Define $f\colon \mathbb{R}\to\mathbb{R}$ by

$$
f(x)=
\begin{cases}
\dfrac{1}{2n},
& x=\dfrac{1}{n},\quad n=2,3,\ldots,\\[6pt]
\dfrac{1}{2n+1},
& x=n,\quad n=2,3,\ldots,\\[6pt]
x, & \text{otherwise}.
\end{cases}
$$

To see that $f$ is injective, observe that the two sets

$$
A=\left\{\frac{1}{n}:n\geq 2\right\},
\qquad
B=\left\{n:n\geq 2\right\}
$$

are mapped injectively into two disjoint subsets of $A$, while every point outside $A\cup B$ remains unchanged. Hence $f$ has an inverse function defined on its image.

For every $x\in(-1,1)$, we have $\lvert f(x)\rvert\leq \lvert x\rvert$. Consequently, by the Squeeze Theorem,

$$
\lim_{x\to 0}f(x)=0=f(0).
$$

Thus, $f$ is continuous at $a=0$, which is now an interior point of its domain.

Nevertheless, consider the sequence

$$
y_n=\frac{1}{2n+1},\qquad n\geq 2.
$$

We have $y_n\to 0=f(0)$, but $f^{-1}(y_n)=n\to+\infty$. Since $f^{-1}(0)=0$, the inverse function is not continuous at $0$.

These two examples demonstrate that the existence of an inverse function, together with continuity at a single point, is insufficient to guarantee the continuity of the inverse at the corresponding point.

The essential difficulty is that points far away from $a$ may have images arbitrarily close to $f(a)$. Continuity of $f$ at $a$ does not prevent this from happening.

## 2. A Correct Formulation: Spivak's Calculus

A mathematically rigorous formulation can be found in Chapter 12, *Inverse Functions*, of Michael Spivak's *Calculus* (Theorem 3).

> **Theorem 1 (Continuity of Inverse Functions).**
> Let $I\subseteq\mathbb{R}$ be an interval. If $f\colon I\to\mathbb{R}$ is continuous and injective on $I$, then its inverse function $f^{-1}\colon f(I)\to I$ is continuous on $f(I)$.

Compared with the original claim, this theorem introduces two important assumptions:

- The domain of $f$ is an interval.
- The function $f$ is continuous on the entire interval, rather than merely at a single point.

Before proving the theorem, we establish an important preliminary result, which also appears in Spivak's *Calculus* (Chapter 12, Theorem 2).

### Lemma: Continuous Injective Functions Are Strictly Monotone

> **Lemma.** Every continuous and injective real-valued function defined on an interval is either strictly increasing or strictly decreasing.

**Proof.**

Let $x_1,x_2,x_3\in I$ satisfy $x_1<x_2<x_3$. We first show that $f(x_2)$ must lie strictly between $f(x_1)$ and $f(x_3)$.

Since $f$ is injective, these three function values are distinct. Suppose, for instance, that

$$
f(x_2)>\max\{f(x_1),f(x_3)\}.
$$

Choose a real number $c$ such that 

$$\max\{f(x_1),f(x_3)\}<c<f(x_2).$$

By the Intermediate Value Theorem applied to $[x_1,x_2]$, there exists $u\in(x_1,x_2)$ such that $f(u)=c$. Similarly, by the Intermediate Value Theorem applied to $[x_2,x_3]$, there exists $v\in(x_2,x_3)$ such that $f(v)=c$. Hence $f(u)=f(v)$, $u\neq v$, contradicting the injectivity of $f$.

The case $f(x_2)<\min\{f(x_1),f(x_3)\}$ can be ruled out by the same argument.

It follows that, whenever $x_1<x_2<x_3$, either

$$
f(x_1)<f(x_2)<f(x_3)\qquad\text{or}\qquad f(x_1)>f(x_2)>f(x_3).
$$

In particular, the direction of monotonicity cannot change.

More precisely, given any two distinct points $p<q$ in $I$, the ordering of $f(p)$ and $f(q)$ determines the ordering of the function values throughout $I$. This follows by applying the preceding observation to consecutive triples in any finite ordered collection of points containing $p$ and $q$.

Therefore, $f$ is either strictly increasing or strictly decreasing on $I$.

$\square$

### Proof of Theorem 1

By the preceding lemma, $f$ is strictly monotone on $I$. Without loss of generality, assume that $f$ is strictly increasing.

Let $a\in I$ and write $b=f(a)$. We wish to prove that $f^{-1}$ is continuous at $b$, that is,

$$
\lim_{\substack{y\to b\\y\in f(I)}}f^{-1}(y)
=f^{-1}(b)=a.
$$

First suppose that $a$ is an interior point of $I$.

Given $\varepsilon>0$, choose $u,v\in I$ such that

$$
a-\varepsilon<u<a<v<a+\varepsilon.
$$

Since $f$ is strictly increasing, $f(u)<f(a)<f(v)$.

Set

$$
\delta=
\min\{f(a)-f(u),\,f(v)-f(a)\}>0.
$$

For any $y$ satisfying $|y-b|<\delta$, we have $f(u)<y<f(v)$. 
Since $f$ is continuous on $[u,v]$, the Intermediate Value Theorem guarantees the existence of some $x\in(u,v)$ such that
$f(x)=y$.
By injectivity, this point is unique. Therefore,
$x=f^{-1}(y)$.

Consequently,

$$
a-\varepsilon<u<f^{-1}(y)<v<a+\varepsilon,
$$

which implies that

$$
|f^{-1}(y)-f^{-1}(b)|<\varepsilon.
$$

This proves the continuity of $f^{-1}$ at $b$.

If $a$ is an endpoint of $I$, an analogous one-sided argument applies. The case in which $f$ is strictly decreasing is also similar.

Since $a\in I$ was arbitrary, $f^{-1}$ is continuous on $f(I)$.

$\square$

## 3. A Stronger Result: Laczkovich and Sós's Real Analysis

At this point, it is natural to ask whether both assumptions concerning $f$ are actually necessary.

In particular, once strict monotonicity has been established, do we still need the continuity of $f$ to prove that its inverse is continuous?

A more general theorem can be found in Miklós Laczkovich and Vera T. Sós's *Real Analysis: Foundations and Functions of One Variable* (Section 10.3, Theorem 10.45).

Remarkably, the continuity of the original function is not required.

> **Theorem 2 (Continuity of the Inverse of a Strictly Monotone Function).**
> Let $I\subseteq\mathbb{R}$ be an interval and let $f\colon I\to\mathbb{R}$ be strictly monotone.
> Then its inverse function $f^{-1}\colon f(I)\to I$ exists, is strictly monotone in the same direction as $f$, and is continuous on $f(I)$.

Note that $f$ itself is not assumed to be continuous, either at a particular point or on the entire interval.

### Proof of Theorem 2

Without loss of generality, suppose that $f$ is strictly increasing. Since every strictly monotone function is injective, its inverse function exists.
Moreover, for any $y_1,y_2\in f(I)$,

$$
y_1<y_2
\implies
f^{-1}(y_1)<f^{-1}(y_2).
$$

Hence $f^{-1}$ is also strictly increasing.

We now prove its continuity.
Let $a\in I$ and write $b=f(a)$.
First suppose that $a$ is an interior point of $I$.
Given $\varepsilon>0$, choose $u,v\in I$ such that

$$
a-\varepsilon<u<a<v<a+\varepsilon.
$$

By strict monotonicity, $f(u)<b<f(v)$. Define

$$
\delta=
\min\{b-f(u),\,f(v)-b\}>0.
$$

For any $y\in f(I)$ satisfying $|y-b|<\delta$, we have $f(u)<y<f(v)$.
Since $f^{-1}$ is strictly increasing, it follows directly that

$$
u=f^{-1}(f(u))
<f^{-1}(y)
<f^{-1}(f(v))=v.
$$

Therefore, $a-\varepsilon<f^{-1}(y)<a+\varepsilon$,
or equivalently,

$$
|f^{-1}(y)-f^{-1}(b)|<\varepsilon.
$$

This establishes the continuity of $f^{-1}$ at $b$.

Now suppose that $a$ is the left endpoint of $I$, where $I$ contains more than one point.

Given $\varepsilon>0$, choose $v\in I$ such that $a<v<a+\varepsilon$
and set $\delta=f(v)-f(a)>0$.
For any $y\in f(I)$ satisfying $|y-b|<\delta$, we have $b\leq y<f(v)$,
and hence

$$
a\leq f^{-1}(y)<v<a+\varepsilon.
$$

Thus,

$$
|f^{-1}(y)-a|<\varepsilon.
$$

The case in which $a$ is the right endpoint of $I$ is analogous. If $I$ consists of a single point, the conclusion is trivial.

The case of a strictly decreasing function follows by a similar argument.

Therefore, $f^{-1}$ is continuous on $f(I)$.

$\square$

The crucial observation is that, unlike in the preceding proof, we do not need the Intermediate Value Theorem. Since we consider only points $y\in f(I)$, the existence of $f^{-1}(y)$ is already guaranteed. Strict monotonicity alone provides the necessary bounds.

### An Example: A Discontinuous Function with a Continuous Inverse

To illustrate the stronger theorem, consider the function $f\colon \mathbb{R}\to\mathbb{R}$ defined by

$$
f(x)=
\begin{cases}
x, & x<0,\\
x+1, & x\geq 0.
\end{cases}
$$

The function $f$ is strictly increasing on $\mathbb{R}$, but it is discontinuous at $x=0$, since

$$
\lim_{x\to 0^-}f(x)=0
\neq 1=f(0).
$$

Its image is $f(\mathbb{R})=(-\infty,0)\cup[1,\infty)$.
The inverse function is given by

$$
f^{-1}(y)=
\begin{cases}
y, & y<0,\\
y-1, & y\geq 1.
\end{cases}
$$

Although $f$ is discontinuous, its inverse is continuous at every point of its domain.

There is no contradiction here: the interval $(0,1)$, as well as the point $0$, does not belong to the domain of $f^{-1}$. In particular, continuity at $y=1$ needs to be checked only relative to $f(\mathbb{R})$.

This example also highlights an important distinction between the two theorems. Under Spivak's assumptions, the Intermediate Value Theorem guarantees that $f(I)$ is itself an interval. Under the assumptions of Laczkovich and Sós, however, the image $f(I)$ need not be an interval.

## Concluding Remarks

The three statements discussed in this post can be summarized as follows:

| Assumptions on $f$ | Conclusion |
| --- | --- |
| Injective and continuous at $a$ | $f^{-1}$ need not be continuous at $f(a)$. |
| Continuous and injective on an interval $I$ | $f^{-1}$ is continuous on $f(I)$. |
| Strictly monotone on an interval $I$ | $f^{-1}$ is continuous on $f(I)$, even if $f$ is discontinuous. |

The logical relationship between the two valid theorems can be expressed as

$$
\begin{gathered}
\text{Continuity and injectivity on an interval}\\
\Downarrow\\
\text{Strict monotonicity on an interval}\\
\Downarrow\\
\text{Continuity of the inverse function}.
\end{gathered}
$$

The continuity of the original function plays an indirect role in Spivak's theorem: together with injectivity and the interval assumption, it guarantees strict monotonicity.

Once strict monotonicity is available, continuity of the original function is no longer needed.

This is a useful example of how examining the precise assumptions of a familiar calculus theorem can reveal both a flaw in its formulation and a stronger mathematical result.

## References

1. Michael Spivak, *Calculus*, 3rd edition, Publish or Perish. Chapter 12, *Inverse Functions*, Theorems 2 and 3.

2. Miklós Laczkovich and Vera T. Sós, *Real Analysis: Foundations and Functions of One Variable*, Undergraduate Texts in Mathematics, Springer, 2015. Section 10.3, Theorem 10.45. [DOI: 10.1007/978-1-4939-2766-1](https://doi.org/10.1007/978-1-4939-2766-1).

*The theorem statements have been paraphrased, and the proofs have been presented in a unified notation for the purposes of this post.*

---

*Last modified: {{ page.last_modified_at | date: "%B %-d, %Y" }}*
