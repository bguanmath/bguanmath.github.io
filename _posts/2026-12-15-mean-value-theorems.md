---
layout: single
title: "Two Mean Value Theorems: Are They Really Equivalent?"
permalink: /posts/2026-12-15-mean-value-theorems/
author_profile: true
last_modified_at: 2026-12-15
---

The Mean Value Theorem for derivatives and the Mean Value Theorem for integrals are two fundamental results in calculus. At first glance, they appear to be essentially the same theorem expressed in two different languages, one in terms of derivatives and the other in terms of integrals.

Indeed, the Fundamental Theorem of Calculus provides a natural connection between them. However, a closer examination reveals a subtle difference in their assumptions. This difference also leads to an interesting question about the continuity of derivatives.

## 0. The Two Mean Value Theorems

Let us begin by stating the two theorems.

**Theorem 1 (Lagrange's Mean Value Theorem).**  
Suppose that $a<b$ and that $f\colon [a,b]\to\mathbb{R}$ satisfies:

- $f$ is continuous on $[a,b]$;
- $f$ is differentiable on $(a,b)$.

Then there exists $\xi\in(a,b)$ such that

$$
f'(\xi)=\frac{f(b)-f(a)}{b-a}.
$$

Geometrically, this theorem states that there is at least one point on the graph of $f$ at which the tangent line is parallel to the secant line joining $(a,f(a))$ and $(b,f(b))$.

**Theorem 2 (Mean Value Theorem for Integrals).**  
Suppose that $a<b$ and that $g\colon [a,b]\to\mathbb{R}$ is continuous on $[a,b]$. Then there exists $\xi\in(a,b)$ such that

$$
\int_a^b g(x)\,dx=g(\xi)(b-a).
$$

Equivalently,

$$
g(\xi)=\frac{1}{b-a}\int_a^b g(x)\,dx.
$$

In other words, a continuous function must attain its average value over an interval at some interior point of that interval.

The similarity between these two conclusions becomes apparent if we formally take $g=f'$ and write

$$
\int_a^b f'(x)\,dx=f(b)-f(a).
$$

But how far can we take this analogy?

## 1. From Lagrange's Mean Value Theorem to the Integral Mean Value Theorem

Suppose that we have already established Lagrange's Mean Value Theorem. We can then derive the Mean Value Theorem for integrals with the help of the Fundamental Theorem of Calculus.

Let $g$ be continuous on $[a,b]$, and define

$$
G(x)=\int_a^x g(t)\,dt.
$$

By the First Fundamental Theorem of Calculus, $G$ is continuous on $[a,b]$ and differentiable on $(a,b)$, with

$$
G'(x)=g(x).
$$

Applying Lagrange's Mean Value Theorem to $G$, we obtain some $\xi\in(a,b)$ such that

$$
G'(\xi)=\frac{G(b)-G(a)}{b-a}.
$$

Since $G(a)=0$ and $G(b)=\int_a^b g(t)\,dt$, it follows that

$$
g(\xi)=\frac{1}{b-a}\int_a^b g(t)\,dt.
$$

This proves the Mean Value Theorem for integrals.

The key observation is that *the continuity of $g$ guarantees the differentiability of its accumulation function $G$*, allowing us to apply Lagrange's Mean Value Theorem.

## 2. Can We Reverse the Argument?

Interestingly, the Mean Value Theorem for integrals can also be proved independently of Lagrange's Mean Value Theorem.

### 2.1. An Independent Proof of the Integral Mean Value Theorem

Since $g$ is continuous on the compact interval $[a,b]$, the Extreme Value Theorem guarantees that $g$ attains its minimum and maximum values. Let

$$
m=\min_{x\in[a,b]}g(x),
\qquad
M=\max_{x\in[a,b]}g(x).
$$

Then $m\leq g(x)\leq M$ for every $x\in[a,b]$. Integrating these inequalities gives

$$
m(b-a)\leq\int_a^b g(x)\,dx\leq M(b-a).
$$

Consequently,

$$
m\leq\frac{1}{b-a}\int_a^b g(x)\,dx\leq M.
$$

If $g$ is constant, any point in $(a,b)$ satisfies the desired conclusion.

Otherwise, by continuity, both integral inequalities are strict, so

$$
m<\frac{1}{b-a}\int_a^b g(x)\,dx<M.
$$

By the Intermediate Value Theorem, there exists $\xi\in(a,b)$ such that

$$
g(\xi)=\frac{1}{b-a}\int_a^b g(x)\,dx.
$$

This proof uses only the Extreme Value Theorem, the order properties of definite integrals, and the Intermediate Value Theorem. In particular, it does not rely on Lagrange's Mean Value Theorem.

### 2.2. From the Integral Mean Value Theorem to Lagrange's Mean Value Theorem

Now suppose that $f$ is continuously differentiable on $[a,b]$, that is, $f\in C^1([a,b])$.

Since $f'$ is continuous, we may apply the Mean Value Theorem for integrals to $f'$. There exists $\xi\in(a,b)$ such that

$$
\int_a^b f'(x)\,dx=f'(\xi)(b-a).
$$

By the Newton–Leibniz formula,

$$
\int_a^b f'(x)\,dx=f(b)-f(a).
$$

Combining these two identities, we obtain

$$
f(b)-f(a)=f'(\xi)(b-a).
$$

This is precisely the conclusion of Lagrange's Mean Value Theorem.

There is, however, an important difference: *we have assumed that $f$ is continuously differentiable, rather than merely differentiable on $(a,b)$*.

>**A remark on circular reasoning.** In many calculus textbooks, the Newton–Leibniz formula is itself established using Lagrange's Mean Value Theorem, particularly through the result that a function with zero derivative must be constant. If we intend the above argument to be an independent proof, this dependency must be avoided.
>
>Fortunately, the zero-derivative result can also be proved directly. Suppose that $H'=0$ on $(a,b)$. For any $a<u<v<b$ and $\varepsilon>0$, consider
>
>$$
>K(x)=H(x)-\varepsilon x.
>$$
>
>Since $K'(x)=-\varepsilon<0$, the maximum of $K$ on $[u,v]$ cannot occur at an interior point, by Fermat's theorem, nor at the right endpoint $v$, by the definition of the derivative. Thus it must occur at $u$, giving
>
>$$
>H(v)-H(u)\leq\varepsilon(v-u).
>$$
>
>Applying the same argument to $-H$ and letting $\varepsilon\to0^+$, we obtain $H(v)=H(u)$. Hence $H$ is constant.
>
>Together with the differentiation part of the Fundamental Theorem of Calculus, this gives an independent justification of the Newton–Leibniz formula for continuously differentiable functions.

Nevertheless, the argument still establishes Lagrange's Mean Value Theorem only under the stronger assumption of continuous differentiability.

## 3. Why Lagrange's Mean Value Theorem Is More General

The distinction lies in the difference between differentiability and continuous differentiability.

Recall the following implications:

$$
\text{Continuously differentiable}
\implies
\text{Differentiable}
\implies
\text{Continuous}.
$$

Neither implication is reversible in general.

Lagrange's Mean Value Theorem does not require the derivative $f'$ to be continuous. In fact, it does not even require $f'$ to be Riemann integrable.

### 3.1. Example 1: A Discontinuous but Integrable Derivative

Consider the function

$$
f(x)=
\begin{cases}
x^2\sin\dfrac{1}{x}, & x\neq0,\\[6pt]
0, & x=0.
\end{cases}
$$

For $x\neq0$, direct differentiation gives $f'(x)=2x\sin\frac{1}{x}-\cos\frac{1}{x}$;
At $x=0$, using the definition of the derivative, we have

$$
\begin{aligned}
f'(0)
&=\lim_{h\to0}\frac{f(h)-f(0)}{h}\\
&=\lim_{h\to0}h\sin\frac{1}{h}\\
&=0.
\end{aligned}
$$

Therefore, $f$ is differentiable everywhere on $\mathbb{R}$, with

$$
f'(x)=
\begin{cases}
2x\sin\dfrac{1}{x}-\cos\dfrac{1}{x},
& x\neq0,\\[6pt]
0, & x=0.
\end{cases}
$$

However, $f'$ is not continuous at the origin. Indeed, taking

$$
x_n=\frac{1}{2n\pi},
\qquad
y_n=\frac{1}{(2n+1)\pi},
$$

we obtain

$$
f'(x_n)=-1,
\qquad
f'(y_n)=1.
$$

Both sequences converge to zero, but their corresponding derivative values converge to different limits. Thus $\lim_{x\to0}f'(x)$ does not exist.

Consequently, $f$ satisfies the hypotheses of Lagrange's Mean Value Theorem on every closed bounded interval, whereas $f'$ fails to satisfy the continuity hypothesis of the classical Integral Mean Value Theorem on any interval containing the origin.

There is a further subtlety. Although $f'$ is discontinuous at zero, it is bounded on every bounded interval and has only one discontinuity. Hence it is Riemann integrable.

The Newton–Leibniz formula remains valid:

$$
\int_a^b f'(x)\,dx=f(b)-f(a).
$$

Applying Lagrange's Mean Value Theorem to $f$, we therefore obtain

$$
\int_a^b f'(x)\,dx
=f(b)-f(a)
=f'(\xi)(b-a)
$$

for some $\xi\in(a,b)$.

In other words, the conclusion of the Integral Mean Value Theorem still holds for $f'$, even though its classical continuity hypothesis is not satisfied.

This example demonstrates that continuity is a sufficient, but not necessary, condition for the conclusion of the Integral Mean Value Theorem.

### 3.2. Example 2: A Derivative That Is Not Riemann Integrable

Let us slightly modify the previous example and consider

$$
F(x)=
\begin{cases}
x^2\sin\dfrac{1}{x^2}, & x\neq0,\\[6pt]
0, & x=0.
\end{cases}
$$

As before, 

$$
F'(x)=
\begin{cases}
2x\sin\frac{1}{x^2}-\frac{2}{x}\cos\frac{1}{x^2},
& x\neq0,\\[6pt]
0, & x=0.
\end{cases}
$$

Thus $F$ is differentiable everywhere on $\mathbb{R}$.

However, unlike the derivative in the previous example, $F'$ is unbounded near the origin.

To see this, take

$$
x_n=\frac{1}{\sqrt{2n\pi}},
\qquad
y_n=\frac{1}{\sqrt{(2n+1)\pi}}.
$$

Then

$$
F'(x_n)
=-2\sqrt{2n\pi}\longrightarrow-\infty,
\quad\text{whereas}\quad
F'(y_n)
=2\sqrt{(2n+1)\pi}\longrightarrow+\infty.
$$

Since every Riemann integrable function on a closed bounded interval must be bounded, $F'$ is not Riemann integrable on $[-1,1]$.

Nevertheless, $F$ is continuous on $[-1,1]$ and differentiable on $(-1,1)$. Lagrange's Mean Value Theorem therefore guarantees the existence of $\xi\in(-1,1)$ such that

$$
F'(\xi)=\frac{F(1)-F(-1)}{2}.
$$

In fact, since $F(1)=F(-1)$, the right-hand side is zero, and $\xi=0$ is one such point.

On the other hand, the expression $\int_{-1}^{1}F'(x)\,dx$ does not exist as a proper Riemann integral. Thus the corresponding integral formulation cannot even be stated as an equality of proper Riemann integrals.

We may consider improper integrals or more general theories of integration, but these lie beyond the framework of the classical Integral Mean Value Theorem.

### 3.3. A Comparison of the Assumptions

Suppose throughout that $f$ is continuous on $[a,b]$. We can summarize the situation as follows:

| Additional assumptions on $f$ | Lagrange's Mean Value Theorem | Classical Integral Mean Value Theorem applied to $f'$ |
| --- | :---: | :---: |
| $f$ is continuously differentiable on $[a,b]$ | Applicable | Applicable |
| $f$ is differentiable and $f'$ is Riemann integrable, but not continuous | Applicable | Hypotheses not satisfied, although the conclusion holds |
| $f$ is differentiable but $f'$ is not Riemann integrable | Applicable | Not applicable |

Therefore, when we identify the integrand $g$ with the derivative $f'$, Lagrange's Mean Value Theorem has a broader scope of applicability than the classical Integral Mean Value Theorem.

The two theorems can be transformed into one another under the assumption of continuous differentiability, but the integral formulation does not directly recover the full generality of Lagrange's Mean Value Theorem.

## 4. How Discontinuous Can a Derivative Be?

The preceding examples show that derivatives need not be continuous. But can a derivative exhibit arbitrary types of discontinuity?

The answer is no. Despite the possible failure of continuity, derivatives possess a remarkable property that is usually associated with continuous functions.

### 4.1. Darboux's Theorem

**Theorem 3 (Darboux's Theorem).**  
Let $f$ be differentiable on an open interval $I$. For any $x_1,x_2\in I$ with $x_1<x_2$, and any real number $\lambda$ strictly between $f'(x_1)$ and $f'(x_2)$, there exists $\xi\in(x_1,x_2)$ such that $f'(\xi)=\lambda$.

In other words, every derivative has the Intermediate Value Property, even if it is not continuous.

This property is also known as the **Darboux property**.

**Proof.** Without loss of generality, suppose that

$$
f'(x_1)<\lambda<f'(x_2).
$$

Define the auxiliary function

$$
h(x)=f(x)-\lambda x.
$$

Then $h'(x)=f'(x)-\lambda$, so that

$$
h'(x_1)<0,
\qquad
h'(x_2)>0.
$$

Since $h$ is continuous on $[x_1,x_2]$, it attains a minimum somewhere on this interval.

However, the minimum cannot occur at $x_1$, because $h'(x_1)<0$. Similarly, it cannot occur at $x_2$, because $h'(x_2)>0$.

Therefore, the minimum must occur at some interior point $\xi\in(x_1,x_2)$.
By Fermat's theorem, $h'(\xi)=0$.
It follows that $f'(\xi)=\lambda$.

The case in which $f'(x_1)>\lambda>f'(x_2)$ can be handled similarly by considering a maximum. $\square$

Darboux's theorem explains why the discontinuities in our previous examples are oscillatory rather than abrupt: a derivative cannot jump from one value to another without taking all intermediate values.

In particular, a derivative cannot have a jump discontinuity or a removable discontinuity.

### 4.2. An Alternative Argument Using L'Hôpital's Rule

Although these restrictions follow from Darboux's theorem, there is another elegant way to establish them using L'Hôpital's rule.

In fact, we can prove a stronger statement.

**Proposition.**  
Suppose that $f$ is differentiable on an open interval containing $c$. If either of the one-sided limits

$$
\lim_{x\to c^-}f'(x),
\qquad
\lim_{x\to c^+}f'(x)
$$

exists as a finite real number, then that limit must equal $f'(c)$.

**Proof.** Suppose first that $\lim\limits_{x\to c^+}f'(x)=L$. Since $f$ is differentiable at $c$, it is continuous at $c$. Therefore,

$$
\lim_{x\to c^+}\bigl(f(x)-f(c)\bigr)=0,
\quad\text{and}\quad
\lim_{x\to c^+}(x-c)=0.
$$

Applying L'Hôpital's rule to this $0/0$ indeterminate form, we obtain

$$
\begin{aligned}
f'(c)
&=\lim_{x\to c^+}\frac{f(x)-f(c)}{x-c}\\
&=\lim_{x\to c^+}\frac{f'(x)}{1}\\
&=L.
\end{aligned}
$$

An identical argument applies to the left-hand limit. $\square$

We can now use this proposition to rule out two familiar types of discontinuity.

#### Removable Discontinuities

Suppose that $f'$ has a removable discontinuity at $c$. By definition, $\lim_{x\to c}f'(x)=L$ exists and is finite, but $L\neq f'(c)$. 
However, the proposition immediately gives $L=f'(c)$, which is a contradiction.
Hence a derivative cannot have a removable discontinuity.

#### Jump Discontinuities

Suppose that $f'$ has a jump discontinuity at $c$. Then both one-sided limits

$$
L_-=\lim_{x\to c^-}f'(x),
\qquad
L_+=\lim_{x\to c^+}f'(x)
$$

exist and are finite, but $L_-\neq L_+$.

Applying the proposition separately to the two one-sided limits, we obtain $L_-=f'(c)=L_+$, again a contradiction.

Hence a derivative cannot have a jump discontinuity.

#### Infinite One-Sided Limits

The same argument also rules out one-sided limits equal to $+\infty$ or $-\infty$ at an interior point where $f$ is differentiable.

For instance, if $\lim\limits_{x\to c^+}f'(x)=+\infty$, then L'Hôpital's rule would give

$$
\lim_{x\to c^+}\frac{f(x)-f(c)}{x-c}=+\infty,
$$

contradicting the existence of the finite derivative $f'(c)$.

Thus, whenever a derivative is discontinuous at an interior point, at least one of its one-sided limits must fail to exist, even in the extended real sense.

The argument above is an alternative illustration of the restrictions on derivatives, rather than a logically independent foundation for the mean value theorems, since L'Hôpital's rule is usually established using Cauchy's Mean Value Theorem.

### 4.3. Returning to the Integral Mean Value Theorem

Darboux's theorem also sheds some light on the first example in Section 3.

For a continuous integrand, continuity plays two distinct roles in the classical Integral Mean Value Theorem:

- It guarantees Riemann integrability.
- It guarantees the Intermediate Value Property.

These two properties can, in fact, replace the continuity assumption. More generally, if a function is Riemann integrable on $[a,b]$ and has the Intermediate Value Property on $(a,b)$, then it attains its integral average at some interior point.

Since every derivative has the Intermediate Value Property by Darboux's theorem, a Riemann integrable derivative automatically satisfies this more general version of the Integral Mean Value Theorem.

This explains why the discontinuous derivative in our first example still satisfies the integral mean value identity, whereas the second example falls outside the framework of proper Riemann integration.

---

The relationship between the two mean value theorems illustrates an important principle in mathematical analysis: similar conclusions do not necessarily imply equivalent hypotheses.

Lagrange's Mean Value Theorem connects the global variation of a function with its local rate of change, without requiring the derivative to be continuous or integrable. The Integral Mean Value Theorem, on the other hand, connects the accumulated value of a function with a value attained at a particular point.

The Fundamental Theorem of Calculus bridges these two perspectives when the appropriate conditions are satisfied. Darboux's theorem then reveals why the connection between them is deeper than continuity alone would suggest: although derivatives may be discontinuous, they retain the Intermediate Value Property.

Differentiability, it turns out, imposes considerably more structure on a derivative than its mere existence might suggest.

---

*Last modified: {{ page.last_modified_at | date: "%B %-d, %Y" }}*
