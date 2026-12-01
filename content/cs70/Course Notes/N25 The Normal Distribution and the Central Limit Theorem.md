---
title: N25 The Normal Distribution and the Central Limit Theorem
Content Type: Readings
Content Area: Probability
description: "Defines the normal distribution, standardizes it by shifting and scaling, and derives its mean and variance. Uses rotational symmetry to show that linear combinations of independent normals are normal, states the central limit theorem, and computes the crossing probability in Buffon's needle problem."
Course: CS 70
pinned: false
Date Published: December 1, 2026
Last Updated: December 1, 2026
Status: Finalized
Footnote: Adapted from CS 70, Fall 2026, Course Notes Note 25. Figures are reproduced from the original note and described in the text.
---

# N25 The Normal Distribution and the Central Limit Theorem

**Previous note** · [[cs70/Course Notes/N24 Continuous Probability Distributions|Note 24 — Continuous Probability Distributions]]

**Source** · [Original course note PDF](https://www.eecs70.org/assets/pdf/notes/n25.pdf)

The normal, or Gaussian, distribution is the most widely used continuous distribution. It has two parameters, $\mu$ and $\sigma^2$, which turn out to be its mean and variance. Averages of many independent observations are approximately normal, and the central limit theorem explains why.

---

## 1. The Normal Distribution

### Definition 25.1 — Normal Distribution

For $\mu\in\mathbb R$ and $\sigma>0$, a continuous random variable $X$ with density

$$
f(x)=\frac{1}{\sqrt{2\pi\sigma^2}}\,e^{-(x-\mu)^2/(2\sigma^2)}
$$

is a **normal random variable** with parameters $\mu$ and $\sigma^2$, written $X\sim N(\mu,\sigma^2)$. The case $\mu=0$, $\sigma=1$ is the **standard normal** distribution.

The density is positive everywhere. It also integrates to $1$, a standard exercise in multivariable calculus.

$$
\int_{-\infty}^{\infty}f(x)\,dx
=\frac{1}{\sqrt{2\pi\sigma^2}}\int_{-\infty}^{\infty}e^{-(x-\mu)^2/(2\sigma^2)}\,dx
=1.
\tag{1}
$$

### Figure 1 — Normal Densities

![[attachments/cs70-n25-figure-1-normal-densities.png|Normal densities for (μ, σ²) = (0, 1), (0, 4), and (2, 1).]]

Each density is a bell-shaped curve, symmetric about $x=\mu$, with width set by $\sigma$. The curves for $(0,1)$ and $(2,1)$ have the same shape, with the second shifted right by $2$. The curve for $(0,4)$ is twice as wide and half as tall, since its total area must still be $1$. Every normal density is a shifted and rescaled copy of the standard one.

### Lemma 25.1 — Shifting and Scaling

If $X\sim N(\mu,\sigma^2)$, then $Y=(X-\mu)/\sigma\sim N(0,1)$. Equivalently, if $Y\sim N(0,1)$, then $X=\sigma Y+\mu\sim N(\mu,\sigma^2)$.

**Proof.** For any $a\le b$, substitute $x=\sigma y+\mu$, so $dx=\sigma\,dy$.

$$
\mathbb P[a\le Y\le b]
=\mathbb P[\sigma a+\mu\le X\le\sigma b+\mu]
=\frac{1}{\sqrt{2\pi\sigma^2}}\int_{\sigma a+\mu}^{\sigma b+\mu}e^{-(x-\mu)^2/(2\sigma^2)}\,dx
=\frac{1}{\sqrt{2\pi}}\int_a^b e^{-y^2/2}\,dy.
$$

This is the standard normal probability of $[a,b]$. Standardizing moves the origin to $\mu$ and measures distance in units of $\sigma$.

### 1.1 Mean and Variance

#### Theorem 25.1 — Moments of the Normal Distribution

If $X\sim N(\mu,\sigma^2)$, then

$$
\mathbb E[X]=\mu
\qquad\text{and}\qquad
\operatorname{Var}(X)=\sigma^2.
$$

**Proof for the standard normal.** The integrand $x\,e^{-x^2/2}$ is an odd function, and it decays fast enough that the integral converges. The contributions from $(-\infty,0]$ and $[0,\infty)$ cancel.

$$
\mathbb E[X]=\frac{1}{\sqrt{2\pi}}\int_{-\infty}^{\infty}x\,e^{-x^2/2}\,dx=0.
$$

For the variance, integrate by parts with $u=x$ and $dv=x\,e^{-x^2/2}\,dx$, so $v=-e^{-x^2/2}$. The boundary term vanishes, and (1) with $\mu=0$, $\sigma=1$ finishes the calculation.

$$
\begin{aligned}
\operatorname{Var}(X)
&=\mathbb E[X^2]-(\mathbb E[X])^2
=\frac{1}{\sqrt{2\pi}}\int_{-\infty}^{\infty}x^2e^{-x^2/2}\,dx\\
&=\frac{1}{\sqrt{2\pi}}\Bigl[-x\,e^{-x^2/2}\Bigr]_{-\infty}^{\infty}
+\frac{1}{\sqrt{2\pi}}\int_{-\infty}^{\infty}e^{-x^2/2}\,dx
=0+1=1.
\end{aligned}
$$

**General case.** By Lemma 25.1, $Y=(X-\mu)/\sigma$ is standard normal, so $\mathbb E[Y]=0$ and $\operatorname{Var}(Y)=1$. Linearity and the scaling rule for variance give

$$
0=\mathbb E[Y]=\frac{\mathbb E[X]-\mu}{\sigma},
\qquad
1=\operatorname{Var}(Y)=\frac{\operatorname{Var}(X)}{\sigma^2}.
$$

Hence $\mathbb E[X]=\mu$ and $\operatorname{Var}(X)=\sigma^2$, which explains the names of the parameters.

Because the standard deviation is $\sigma$, Chebyshev's inequality guarantees that at least $3/4$ of the distribution lies within $2\sigma$ of $\mu$. This is the precise sense in which $\sigma$ sets the width.

#### Computing Normal Probabilities

Lemma 25.1 reduces every normal calculation to the standard normal. Tables and software give the standard normal distribution, and for $X\sim N(\mu,\sigma^2)$ and standard normal $Y$,

$$
\mathbb P[X\le a]=\mathbb P\!\left[Y\le\frac{a-\mu}{\sigma}\right].
$$

For example, if $X\sim N(10,4)$, then $\mathbb P[X\le 13]=\mathbb P[Y\le 1.5]$.

### 1.2 Sums of Independent Normal Random Variables

A sum of independent normal random variables is again normal. For two independent standard normals, the proof uses the rotational symmetry of their joint density. Lemma 25.1 then handles general means and variances. The argument follows B. Eisenberg and R. Sullivan, "Why Is the Sum of Independent Normal Random Variables Normal?", *Mathematics Magazine* 81(5).

#### Theorem 25.2 — Combining Independent Standard Normals

Let $X\sim N(0,1)$ and $Y\sim N(0,1)$ be independent, and let $a,b\in\mathbb R$ be constants, not both zero. Then

$$
Z=aX+bY\sim N(0,a^2+b^2).
$$

**Proof.** By independence, the joint density is the product of the marginal densities.

$$
f(x,y)=f(x)\,f(y)=\frac{1}{2\pi}\,e^{-(x^2+y^2)/2}.
$$

This density depends only on $x^2+y^2$, the squared distance from $(x,y)$ to the origin.

#### Figure 2 — The Two-Dimensional Standard Normal Density

![[attachments/cs70-n25-figure-2-joint-density.png|Surface plot of the joint density of two independent standard normals, a circular bell peaking near 0.16 at the origin.]]

The surface is a circular bell centered at the origin, with peak height $1/(2\pi)\approx0.16$. Its level curves are circles. If $T$ is any rotation of $\mathbb R^2$ about the origin, then $f(T(x,y))=f(x,y)$, so for every region $A\subseteq\mathbb R^2$,

$$
\mathbb P[(X,Y)\in A]=\mathbb P[(X,Y)\in T(A)].
\tag{2}
$$

Fix $t\in\mathbb R$. The event $Z\le t$ is the event that $(X,Y)$ lies in the half plane

$$
A=\{(x,y): ax+by\le t\}.
$$

Its boundary line $ax+by=t$ lies at distance $|t|/\sqrt{a^2+b^2}$ from the origin. The origin lies in $A$ exactly when $t\ge0$. A rotation therefore carries $A$ to the half plane

$$
T(A)=\left\{(x,y): x\le\frac{t}{\sqrt{a^2+b^2}}\right\}.
$$

#### Figure 3 — Rotating the Half Plane

![[attachments/cs70-n25-figure-3-half-plane-rotation.png|The shaded half plane ax + by ≤ t, whose boundary is at distance t/√(a²+b²) from the origin, is rotated by T into the half plane x ≤ t/√(a²+b²).]]

On the left, the shaded region lies below the slanted line $ax+by=t$, and the perpendicular from the origin to the line has length $d=t/\sqrt{a^2+b^2}$. The rotation $T$ turns that perpendicular to point along the positive $x$-axis. The boundary becomes the vertical line $x=d$, and the shaded region becomes everything to its left.

By (2), the rotation does not change the probability.

$$
\mathbb P[Z\le t]
=\mathbb P[(X,Y)\in A]
=\mathbb P[(X,Y)\in T(A)]
=\mathbb P\!\left[X\le\frac{t}{\sqrt{a^2+b^2}}\right]
=\mathbb P\!\left[\sqrt{a^2+b^2}\,X\le t\right].
$$

This holds for every $t$, so $Z$ has the same distribution as $\sqrt{a^2+b^2}\,X$. By Lemma 25.1, that distribution is $N(0,a^2+b^2)$.

#### Corollary 25.1 — Combining Independent Normals

Let $X\sim N(\mu_X,\sigma_X^2)$ and $Y\sim N(\mu_Y,\sigma_Y^2)$ be independent. For constants $a,b$, not both zero,

$$
Z=aX+bY\sim N\!\left(a\mu_X+b\mu_Y,\;a^2\sigma_X^2+b^2\sigma_Y^2\right).
$$

**Proof.** By Lemma 25.1, $Z_1=(X-\mu_X)/\sigma_X$ and $Z_2=(Y-\mu_Y)/\sigma_Y$ are independent standard normals. Substituting $X=\mu_X+\sigma_XZ_1$ and $Y=\mu_Y+\sigma_YZ_2$ gives

$$
Z=(a\mu_X+b\mu_Y)+(a\sigma_XZ_1+b\sigma_YZ_2).
$$

By Theorem 25.2, the second term $Z'$ is $N(0,a^2\sigma_X^2+b^2\sigma_Y^2)$. Adding the constant $a\mu_X+b\mu_Y$ shifts the mean without changing the variance, so Lemma 25.1 shows that $Z$ is normal with the stated parameters.

By induction, any linear combination of finitely many independent normal random variables is normal, provided not all coefficients are zero.

---

## 2. The Central Limit Theorem

Let $X_1,X_2,\ldots$ be i.i.d. with mean $\mu$ and finite variance $\sigma^2$, and let $S_n=\sum_{i=1}^nX_i$. The weak law of large numbers from Note 23 says that the sample average $S_n/n$ is unlikely to deviate from $\mu$ by any fixed $\varepsilon>0$ when $n$ is large.

The central limit theorem says more. For large $n$, the **shape** of the distribution of $S_n/n$ is approximately normal with mean $\mu$ and variance $\sigma^2/n$. The mean and variance were already known from Note 23. The new claim is that the distribution becomes normal. Because the standard deviation $\sigma/\sqrt n$ shrinks, the bell concentrates into a spike at $\mu$.

For reference, the $N(\mu,\sigma^2)$ density has height $1/\sqrt{2\pi\sigma^2}\approx0.4/\sigma$ at its peak. About $50\%$ of its mass lies within $0.67\sigma$ of the mean, and about $99.7\%$ lies within $3\sigma$. Deviations are measured on the scale of $\sigma$, not $\sigma^2$.

A limit that does not depend on $n$ requires standardizing the sample average.

$$
\frac{S_n/n-\mu}{\sigma/\sqrt n}=\frac{S_n-n\mu}{\sigma\sqrt n}.
$$

### Theorem 25.3 — Central Limit Theorem

Let $X_1,X_2,\ldots$ be i.i.d. random variables with finite mean $\mathbb E[X_i]=\mu$ and finite variance $\operatorname{Var}(X_i)=\sigma^2>0$, and let $S_n=\sum_{i=1}^nX_i$. The distribution of $(S_n-n\mu)/(\sigma\sqrt n)$ converges to $N(0,1)$. For every constant $c\in\mathbb R$,

$$
\mathbb P\!\left[\frac{S_n-n\mu}{\sigma\sqrt n}\le c\right]
\longrightarrow
\frac{1}{\sqrt{2\pi}}\int_{-\infty}^{c}e^{-x^2/2}\,dx
\qquad\text{as }n\to\infty.
$$

The original distribution of $X_i$ affects the limit only through $\mu$ and $\sigma^2$. The mean sets the center, and the variance sets the width for a given $n$ and the rate at which the bell narrows. Any distribution with finite mean and variance, however irregular, has approximately normal averages.

This explains why averaged quantities, such as mean wealth, mean height, or the result of a repeated physical measurement, look normal. It also gives a heuristic reason why some individual measurements, such as height, are roughly normal: each one combines many small, roughly independent factors, including nutrition, environment, and genetics.

---

## 3. Extra: Buffon's Needle

Buffon's needle problem, posed in the 18th century by Georges-Louis Leclerc, Comte de Buffon, uses a random experiment to estimate $\pi$.

### Figure 4 — The Experiment

![[attachments/cs70-n25-figure-4-buffons-needle.png|A needle of length ℓ is thrown onto a board ruled with horizontal lines spaced ℓ apart; some landed needles cross a line and some do not.]]

A needle of length $\ell$ is thrown onto a board ruled with horizontal lines spaced $\ell$ apart. In the figure, some needles cross a line and others land strictly between two lines. Assuming a perfectly random throw, the probability of a crossing is exactly $2/\pi$.

Repeating the throw many times and recording the fraction of crossings estimates $2/\pi$, and therefore $\pi$, by the law of large numbers. Chebyshev's inequality, as in Note 23, gives a sufficient number of throws for a target accuracy and confidence.

### 3.1 Integrating a Joint Density

Two random variables determine where the needle lands relative to the lines.

- $Y$ is the vertical distance from the needle's midpoint to the nearest line, with $0\le Y\le\ell/2$.
- $\Theta$ is the angle between the needle and the vertical, with $-\pi/2\le\Theta\le\pi/2$.

For a perfectly random throw, $(Y,\Theta)$ is uniform over the rectangle $[0,\ell/2]\times[-\pi/2,\pi/2]$. The rectangle has area $\pi\ell/2$, so

$$
f(y,\theta)=
\begin{cases}
\dfrac{2}{\pi\ell}, & (y,\theta)\in[0,\ell/2]\times[-\pi/2,\pi/2],\\[1ex]
0, & \text{otherwise}.
\end{cases}
\tag{3}
$$

Equivalently, $Y$ and $\Theta$ are independent and each is uniform on its range. The density integrates to $1$. This integral is the volume under the surface $f(y,\theta)$, just as a single-variable integral is the area under a curve.

$$
\int_{-\pi/2}^{\pi/2}\int_0^{\ell/2}\frac{2}{\pi\ell}\,dy\,d\theta
=\int_{-\pi/2}^{\pi/2}\frac{2}{\pi\ell}\cdot\frac{\ell}{2}\,d\theta
=\int_{-\pi/2}^{\pi/2}\frac1\pi\,d\theta
=1.
$$

Let $E$ be the event that the needle crosses a line. Each endpoint sits at vertical distance $(\ell/2)\cos\Theta$ from the midpoint. The needle crosses the nearest line exactly when that distance reaches $Y$.

$$
\mathbb P[E]
=\mathbb P\!\left[Y\le\tfrac{\ell}{2}\cos\Theta\right]
=\int_{-\pi/2}^{\pi/2}\int_0^{(\ell/2)\cos\theta}f(y,\theta)\,dy\,d\theta.
$$

Substituting (3) and integrating gives the claimed probability.

$$
\mathbb P[E]
=\int_{-\pi/2}^{\pi/2}\frac{2}{\pi\ell}\cdot\frac{\ell}{2}\cos\theta\,d\theta
=\frac1\pi\int_{-\pi/2}^{\pi/2}\cos\theta\,d\theta
=\frac1\pi\Bigl[\sin\theta\Bigr]_{-\pi/2}^{\pi/2}
=\frac2\pi.
$$
