---
title: N24 Continuous Probability Distributions
Content Type: Readings
Content Area: Probability
description: "Develops continuous uniform distributions, densities and cumulative distributions, expectation and variance, joint and conditional densities, independence, and total probability. Derives the moments and survival function of the exponential distribution and connects it to the geometric distribution."
Course: CS 70
pinned: false
Date Published: November 24, 2026
Last Updated: November 24, 2026
Status: Finalized
Footnote: Adapted from CS 70, Fall 2026, Course Notes Note 24. The exponential density plot is described in the text.
---

# N24 Continuous Probability Distributions

**Previous note** · [[cs70/Course Notes/N23 Concentration Inequalities and the Laws of Large Numbers|Note 23 — Concentration Inequalities and the Laws of Large Numbers]]

**Source** · [Original course note PDF](https://www.eecs70.org/assets/pdf/notes/n24.pdf)

A position, a waiting time, or a direction can range over an interval of real numbers. To model such quantities, we assign probabilities to intervals and use integrals where discrete probability uses sums.

---

## 1. Continuous Uniform Probability Space

Spin an unbiased wheel with circumference $\ell>0$ and record the position $X$ of its pointer along the rim. If the wheel had $m$ evenly spaced stops, the outcomes would be $0,\ell/m,2\ell/m,\ldots,(m-1)\ell/m$, each with probability $1/m$. With a continuous rim, each point has probability zero. Countable additivity still gives the probability of a countable disjoint union, but the interval is an uncountable union of points.

Uniformity makes interval probability proportional to length. For $0\le a\le b\le\ell$,

$$
\mathbb P[a\le X\le b]=\frac{b-a}{\ell}.
$$

Endpoint inclusion makes no difference because every point has probability zero. For a countable disjoint union of intervals $E_i$, add their probabilities. For example, the probability that the pointer lands in the first or third quadrant is $1/4+1/4=1/2$. Measure theory formalizes which more general subsets can be assigned probabilities.

---

## 2. Continuous Random Variables

A probability density describes the distribution by specifying the probability of every interval.

### Definition 24.1 — Probability Density Function

A **probability density function** (PDF) is a nonnegative function $f$ on $\mathbb R$ with total integral $1$. The distribution of a random variable $X$ with density $f$ satisfies

$$
\mathbb P[a\le X\le b]=\int_a^b f(x)\,dx,
\qquad
\mathbb P[X\in\mathbb R]=\int_{-\infty}^{\infty}f(x)\,dx=1.
\tag{1}
$$

For the uniform distribution on $[0,\ell]$, the density is a constant $c$ on that interval and zero elsewhere. Normalization requires $c\ell=1$, so

$$
f(x)=
\begin{cases}
1/\ell, & 0\le x\le\ell,\\
0, & \text{otherwise}.
\end{cases}
$$

A density can exceed $1$. For example, the uniform distribution on $[0,1/2]$ has density $2$ throughout that interval. Probability comes from the area under the curve. For small $\Delta x>0$ where the density is continuous,

$$
\mathbb P[x\le X\le x+\Delta x]
=\int_x^{x+\Delta x}f(z)\,dz
\approx f(x)\,\Delta x.
\tag{2}
$$

This gives $f(x)$ the interpretation of probability per unit length near $x$.

### 2.1 Cumulative Distribution Function

The **cumulative distribution function** (CDF) gives the probability accumulated up to $x$.

$$
F(x)=\mathbb P[X\le x]=\int_{-\infty}^x f(z)\,dz.
\tag{3}
$$

At points where $f$ is continuous, the fundamental theorem of calculus gives $F'(x)=f(x)$. To see the link to discrete probability, divide the real line into intervals $(x_j,x_{j+1}]$ of width $\Delta x$, where $x_j=j\Delta x$. Then

$$
F(x_i)=\sum_{j<i}\mathbb P[x_j<X\le x_{j+1}]
\approx\sum_{j<i} f(x_j)\,\Delta x.
$$

The approximation is a Riemann sum. Taking the mesh width to zero gives the integral in (3) for the densities considered here.

### 2.2 Expectation and Variance

The expectation integral weights each value by its density, just as the discrete formula weights each value by its probability mass.

#### Definition 24.2 — Expectation

For a continuous random variable $X$ with density $f$ and finite expectation,

$$
\mathbb E[X]=\int_{-\infty}^{\infty}x f(x)\,dx.
$$

#### Definition 24.3 — Variance

Writing $\mu=\mathbb E[X]$ and assuming a finite second moment, the variance is

$$
\begin{aligned}
\operatorname{Var}(X)
&=\mathbb E[(X-\mu)^2]=\mathbb E[X^2]-\mu^2\\
&=\int_{-\infty}^{\infty}x^2 f(x)\,dx
-\left(\int_{-\infty}^{\infty}x f(x)\,dx\right)^2.
\end{aligned}
$$

#### Example — Uniform Distribution on $[0,\ell]$

For density $1/\ell$ on $[0,\ell]$, the mean is the interval's midpoint.

$$
\mathbb E[X]=\frac1\ell\int_0^\ell x\,dx=\frac\ell2,
\qquad
\mathbb E[X^2]=\frac1\ell\int_0^\ell x^2\,dx=\frac{\ell^2}{3}.
$$

The variance is $\ell^2/3-(\ell/2)^2=\ell^2/12$, and it scales with the square of the interval length.

### 2.3 Joint Density

A joint density assigns probabilities to regions in the plane. For intervals of $X$ and $Y$, the relevant region is a rectangle.

#### Definition 24.4 — Joint Density

A **joint density** $f_{X,Y}$ is nonnegative on $\mathbb R^2$ and integrates to $1$ over the whole plane. For $a\le b$ and $c\le d$,

$$
\mathbb P[a\le X\le b,\ c\le Y\le d]
=\int_c^d\int_a^b f_{X,Y}(x,y)\,dx\,dy.
$$

For a small rectangle near a point where the density is continuous,

$$
\begin{aligned}
\mathbb P[x\le X\le x+\Delta x,\ y\le Y\le y+\Delta y]
&=\int_y^{y+\Delta y}\int_x^{x+\Delta x}f_{X,Y}(u,v)\,du\,dv\\
&\approx f_{X,Y}(x,y)\,\Delta x\,\Delta y.
\end{aligned}
\tag{4}
$$

Thus $f_{X,Y}(x,y)$ measures probability per unit area near $(x,y)$.

#### Definition 24.5 — Marginal and Conditional Density

To get the density of one variable, integrate the joint density over the other variable.

$$
f_X(x)=\int_{-\infty}^{\infty} f_{X,Y}(x,y)\,dy,
\qquad
f_Y(y)=\int_{-\infty}^{\infty} f_{X,Y}(x,y)\,dx.
$$

For $x$ with $f_X(x)>0$, the **conditional density** of $Y$ given $X=x$ is

$$
f_{Y\mid X}(y\mid x)=\frac{f_{X,Y}(x,y)}{f_X(x)}.
$$

For the small-interval interpretation, take $A=\{x\le X\le x+\Delta x\}$ and $B=\{y\le Y\le y+\Delta y\}$. Using (2) and (4) in $\mathbb P[B\mid A]=\mathbb P[A\cap B]/\mathbb P[A]$ gives

$$
\mathbb P[B\mid A]
\approx\frac{f_{X,Y}(x,y)\,\Delta x\,\Delta y}{f_X(x)\,\Delta x}
=f_{Y\mid X}(y\mid x)\,\Delta y.
$$

The ratio of densities arises by shrinking the intervals where those approximations apply. The event $X=x$ itself has probability zero.

### 2.4 Independence

#### Definition 24.6 — Independence for Continuous Random Variables

The variables $X$ and $Y$ are independent if every pair of interval events factors.

$$
\mathbb P[a\le X\le b,\ c\le Y\le d]
=\mathbb P[a\le X\le b]\,\mathbb P[c\le Y\le d]
\qquad\text{for all }a\le b,\ c\le d.
$$

#### Theorem 24.1 — Joint Density of Independent Variables

For independent variables with marginal densities $f_X$ and $f_Y$, a joint density is their product.

$$
f_{X,Y}(x,y)=f_X(x)f_Y(y).
$$

Indeed, integrating $f_X(x)f_Y(y)$ over any rectangle gives the product of the two interval probabilities, which equals the joint probability by independence. Joint densities for the same distribution agree almost everywhere, meaning that differences on a set of area zero do not affect probabilities. Conversely, if the joint density factors this way, the same rectangle calculation gives independence.

**Exercise.** Show that independence gives $f_{Y\mid X}(y\mid x)=f_Y(y)$ whenever $f_X(x)>0$, using the product form for the joint density.

### 2.5 Total Probability

For discrete $X$, total probability averages $\mathbb P[A\mid X=x]$ using the masses $\mathbb P[X=x]$. For continuous $X$ with density $f_X$, the corresponding average is

$$
\mathbb P[A]=\int_{-\infty}^{\infty}\mathbb P[A\mid X=x]f_X(x)\,dx.
$$

For $A=\{y\le Y\le y+\Delta y\}$ and small $\Delta y$, the conditional probability is approximately $f_{Y\mid X}(y\mid x)\,\Delta y$. The resulting density identity also follows directly by substituting $f_{X,Y}(x,y)=f_{Y\mid X}(y\mid x)f_X(x)$ into the marginal integral.

$$
f_Y(y)=\int_{-\infty}^{\infty}f_{X,Y}(x,y)\,dx
=\int_{-\infty}^{\infty}f_{Y\mid X}(y\mid x)f_X(x)\,dx.
$$

---

## 3. Exponential Distribution

The exponential distribution models a waiting time measured on a continuous scale. It plays the role that the geometric distribution plays for the number of discrete trials until a first success.

### Definition 24.7 — Exponential Distribution

For a rate $\lambda>0$, an exponential random variable $X\sim\operatorname{Exp}(\lambda)$ has density

$$
f(x)=
\begin{cases}
\lambda e^{-\lambda x}, & x\ge 0,\\
0, & x<0.
\end{cases}
$$

The density is nonnegative and integrates to $\int_0^\infty\lambda e^{-\lambda x}\,dx=1$.

#### Figure 1 — Exponential Densities at Three Rates

The source plots the densities for $\lambda=0.5,1,2$. Each curve starts at height $\lambda$ when $x=0$ and decays to zero. A larger $\lambda$ gives a higher starting density and a faster decay, concentrating more of the unit area near zero.

### 3.1 Mean and Variance of an Exponential Random Variable

#### Theorem 24.2 — Exponential Moments

If $X\sim\operatorname{Exp}(\lambda)$, then $\mathbb E[X]=1/\lambda$ and $\operatorname{Var}(X)=1/\lambda^2$.

**Proof.** Integration by parts gives

$$
\begin{aligned}
\mathbb E[X]
&=\int_0^\infty\lambda x e^{-\lambda x}\,dx\\
&=\left[-x e^{-\lambda x}\right]_0^\infty+\int_0^\infty e^{-\lambda x}\,dx
=\frac1\lambda.
\end{aligned}
$$

Applying integration by parts again,

$$
\begin{aligned}
\mathbb E[X^2]
&=\int_0^\infty\lambda x^2 e^{-\lambda x}\,dx\\
&=\left[-x^2e^{-\lambda x}\right]_0^\infty+\int_0^\infty 2x e^{-\lambda x}\,dx
=\frac2\lambda\mathbb E[X]
=\frac{2}{\lambda^2}.
\end{aligned}
$$

Hence $\operatorname{Var}(X)=2/\lambda^2-(1/\lambda)^2=1/\lambda^2$.

### 3.2 The Geometric Distribution in Continuous Time

For $t\ge 0$, the probability of waiting longer than $t$ is the **survival function**.

$$
\mathbb P[X>t]=\int_t^\infty\lambda e^{-\lambda x}\,dx=e^{-\lambda t}.
\tag{5}
$$

Now run independent trials spaced $\delta$ seconds apart, starting at time $\delta$, each with success probability $p=\lambda\delta$. Let $Y_\delta$ be the elapsed time through the first successful trial. For integers $k\ge 0$,

$$
\mathbb P[Y_\delta>k\delta]=(1-p)^k=(1-\lambda\delta)^k.
$$

For any fixed $t>0$, there are $\lfloor t/\delta\rfloor$ trials through time $t$. Thus

$$
\mathbb P[Y_\delta>t]
=(1-\lambda\delta)^{\lfloor t/\delta\rfloor}
\longrightarrow e^{-\lambda t}
\qquad\text{as }\delta\to0.
\tag{6}
$$

This agrees with (5). The geometric parameter $p$ is a probability per trial, while the exponential parameter $\lambda$ is a rate per unit time and can exceed $1$.

**Next note** · [[cs70/Course Notes/N25 The Normal Distribution and the Central Limit Theorem|Note 25 — The Normal Distribution and the Central Limit Theorem]]
