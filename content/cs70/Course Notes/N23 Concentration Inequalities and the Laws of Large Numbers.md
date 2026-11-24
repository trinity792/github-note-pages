---
title: N23 Concentration Inequalities and the Laws of Large Numbers
Content Type: Readings
Content Area: Probability
description: "Proves Markov's and Chebyshev's inequalities, uses them to choose sample sizes for estimating a coin bias or a population mean, and proves the finite-variance case of the weak law of large numbers."
Course: CS 70
pinned: false
Date Published: November 24, 2026
Last Updated: November 24, 2026
Status: Finalized
Footnote: Adapted from CS 70, Fall 2026, Course Notes Note 23. The seesaw figure is described in the text.
---

# N23 Concentration Inequalities and the Laws of Large Numbers

**Previous note** · [[cs70/Course Notes/N22 Standardization, Covariance, and Correlation|Note 22 — Standardization, Covariance, and Correlation]]

**Source** · [Original course note PDF](https://www.eecs70.org/assets/pdf/notes/n23.pdf)

To estimate the unknown heads probability $p$ of a coin, toss it independently $n$ times, count the heads $S_n$, and use $\hat p=S_n/n$. Since $\mathbb E[S_n]=np$, the estimator is unbiased, meaning $\mathbb E[\hat p]=p$ for every $n$. Increasing $n$ makes the estimate more reliable. For any finite $n$ and $0<p<1$, though, all heads and all tails remain possible, with probabilities $p^n$ and $(1-p)^n$ respectively.

Given a tolerance $\varepsilon>0$ and a failure probability $0<\delta<1$, the goal is $\mathbb P[|\hat p-p|\le\varepsilon]\ge 1-\delta$. Chebyshev's inequality will show that $n\ge 1/(4\varepsilon^2\delta)$ suffices.

---

## 1. Markov's Inequality

### Theorem 23.1 — Markov's Inequality

For a nonnegative random variable $X$ with finite mean and any $c>0$,

$$
\mathbb P[X\ge c]\le\frac{\mathbb E[X]}{c}.
$$

**Proof for discrete $X$.** In the sum for the expectation, discard the nonnegative contributions from $a<c$. On the remaining terms, replace $a$ with the lower bound $c$.

$$
\mathbb E[X]
=\sum_a a\,\mathbb P[X=a]
\ge\sum_{a\ge c}a\,\mathbb P[X=a]
\ge c\sum_{a\ge c}\mathbb P[X=a]
=c\,\mathbb P[X\ge c].
$$

Dividing by $c$ gives the bound. For example, if scores are nonnegative and the mean is positive, at most half the scores can reach twice the mean.

**Indicator proof.** Write $\mathbf 1_A$ for the indicator of event $A$, equal to $1$ when $A$ occurs and $0$ otherwise. Since $X\ge 0$, we have $X\ge c\,\mathbf 1_{\{X\ge c\}}$. Taking expectations gives $\mathbb E[X]\ge c\,\mathbb E[\mathbf 1_{\{X\ge c\}}]=c\,\mathbb P[X\ge c]$. This proof also applies to continuous variables.

### Figure 1 — The Seesaw Interpretation

![[attachments/cs70-n23-figure-1-seesaw.png|Markov’s inequality as a seesaw balanced at the mean, with the tail shaded beyond kμ.]]

Think of the probability distribution as unit mass on a seesaw balanced at its mean $\mu>0$. To maximize the mass at or beyond $k\mu$ for $k>1$, place that mass at $k\mu$, where it has the shortest possible lever arm on the right. Place the remaining mass at $0$, where it has the longest possible lever arm on the left. The distances from the fulcrum are $(k-1)\mu$ on the right and $\mu$ on the left. The balancing masses are $1/k$ at $k\mu$ and $(k-1)/k$ at $0$. Thus $1/k$ is the largest possible tail mass when all we know is nonnegativity and the mean.

### Example — Fair Coin Tosses

For $X\sim\operatorname{Binomial}(n,1/2)$, the expected number of heads is $n/2$. Markov's inequality gives

$$
\mathbb P[X\ge 3n/4]\le\frac{n/2}{3n/4}=\frac23.
$$

The exact binomial tail depends on $n$.

$$
\mathbb P[X\ge 3n/4]=2^{-n}\sum_{k=\lceil 3n/4\rceil}^{n}\binom nk.
$$

It is about $5.5\times10^{-2}$ for $n=10$ and $2.8\times10^{-7}$ for $n=100$. Markov's bound stays at $2/3$ in both cases.

---

## 2. Chebyshev's Inequality

Variance controls the probability of a large deviation on either side of the mean.

### Theorem 23.2 — Chebyshev's Inequality

If $X$ has mean $\mu$ and finite variance, then for any $c>0$,

$$
\mathbb P[|X-\mu|\ge c]\le\frac{\operatorname{Var}(X)}{c^2}.
$$

**Proof.** The variable $Y=(X-\mu)^2$ is nonnegative, has expectation $\operatorname{Var}(X)$, and satisfies $Y\ge c^2$ exactly when $|X-\mu|\ge c$. Apply Markov's inequality to $Y$ at threshold $c^2$.

$$
\mathbb P[|X-\mu|\ge c]
=\mathbb P[Y\ge c^2]
\le\frac{\mathbb E[Y]}{c^2}
=\frac{\operatorname{Var}(X)}{c^2}.
$$

### Corollary 23.1 — Deviations in Standard Deviations

If $0<\sigma=\sqrt{\operatorname{Var}(X)}<\infty$, take $c=k\sigma$ for $k>0$.

$$
\mathbb P[|X-\mu|\ge k\sigma]\le\frac{1}{k^2}.
$$

For example, the chance of a deviation of at least two standard deviations is at most $1/4$. If $\sigma=0$, then $X=\mu$ almost surely and the probability of exceeding any positive distance from $\mu$ is zero.

### Example — Fair Coin Tosses Revisited

For $X\sim\operatorname{Binomial}(n,1/2)$, we have $\mu=n/2$ and $\operatorname{Var}(X)=n/4$. Reaching $3n/4$ heads requires a deviation of at least $n/4$ from the mean, so

$$
\mathbb P[X\ge 3n/4]
=\mathbb P[X-n/2\ge n/4]
\le\mathbb P[|X-n/2|\ge n/4]
\le\frac{n/4}{(n/4)^2}
=\frac4n.
$$

This bound is smaller than Markov's $2/3$ for $n>6$, and it tends to zero as $n$ grows.

---

## 3. Applications

Chebyshev's inequality turns a variance calculation into a sufficient sample size.

### 3.1 Estimating the Bias of a Coin

Let $X_i$ be the indicator of heads on toss $i$. The $X_i$ are independent Bernoulli random variables with mean $p$ and variance $\sigma^2=p(1-p)$. The estimator is $\hat p=n^{-1}\sum_{i=1}^n X_i$. Linearity gives its mean, and independence lets us add the variances.

$$
\mathbb E[\hat p]=\frac1n\sum_{i=1}^n\mathbb E[X_i]=p,
\qquad
\operatorname{Var}(\hat p)=\frac1{n^2}\sum_{i=1}^n\operatorname{Var}(X_i)=\frac{\sigma^2}{n}.
$$

Applying Chebyshev's inequality gives

$$
\mathbb P[|\hat p-p|\ge\varepsilon]\le\frac{\sigma^2}{n\varepsilon^2}.
$$

To make this probability at most $\delta$, it suffices to take $n\ge\sigma^2/(\varepsilon^2\delta)$. The variance depends on the unknown $p$, but $p(1-p)=1/4-(p-1/2)^2\le 1/4$. A sufficient sample size for every $p$ is therefore

$$
n\ge\frac{1}{4\varepsilon^2\delta}.
$$

With $\varepsilon=0.1$ and $\delta=0.05$, $500$ tosses suffice for an error of at most $0.1$ with probability at least $95\%$.

The same model applies when estimating the proportion of Democrats in a population by sampling people uniformly **with replacement**. Each sampled person contributes a $0$ or $1$, and replacement makes the draws independent. To achieve an error of at most one percentage point with probability at least $95\%$, this bound gives $50{,}000$ samples. The bound depends on accuracy and confidence, and is independent of the population size. Sharper concentration bounds can reduce the sufficient sample size.

### 3.2 Estimating a General Expectation

For independent observations $X_1,\ldots,X_n$ with common mean $\mu$ and finite variance $\sigma^2$, let $\hat\mu=n^{-1}\sum_{i=1}^n X_i$. As before, $\mathbb E[\hat\mu]=\mu$ and $\operatorname{Var}(\hat\mu)=\sigma^2/n$. These calculations only need independence and matching means and variances.

If $\mu>0$ and the target is relative error $\varepsilon$, use the threshold $\varepsilon\mu$. Then

$$
\mathbb P[|\hat\mu-\mu|\ge\varepsilon\mu]
\le\frac{\sigma^2}{n\varepsilon^2\mu^2},
\qquad
n\ge\frac{\sigma^2}{\mu^2}\cdot\frac{1}{\varepsilon^2\delta}
$$

suffices to make the probability at most $\delta$. When $\mu$ and $\sigma^2$ are unknown, a positive lower bound for $\mu$ and an upper bound for $\sigma^2$ give a conservative sample size.

For the handout's wealth example, one individual with wealth $50$ billion in a population of $325$ million contributes $(50\times10^9-\mu)^2/(325\times10^6)$ dollars squared to the population variance. If $\mu$ is small compared with $50$ billion, this contribution alone is about $7.7\times10^{12}$. Rare, extremely wealthy people can have a large effect on the true mean, so uniform samples that miss them can substantially underestimate it.

---

## 4. The Law of Large Numbers

### Theorem 23.3 — Weak Law of Large Numbers

Let $X_1,X_2,\ldots$ be independent and identically distributed (i.i.d.) random variables with finite mean $\mu$, and write $S_n=\sum_{i=1}^n X_i$. For every $\varepsilon>0$,

$$
\mathbb P\!\left[\left|\frac{S_n}{n}-\mu\right|\ge\varepsilon\right]\longrightarrow 0
\qquad\text{as }n\to\infty.
$$

**Proof when the common variance $\sigma^2$ is finite.** The average has mean $\mu$ and variance $\sigma^2/n$. For each fixed $\varepsilon>0$, Chebyshev's inequality gives

$$
\mathbb P\!\left[\left|\frac{S_n}{n}-\mu\right|\ge\varepsilon\right]
\le\frac{\sigma^2}{n\varepsilon^2}
\longrightarrow 0.
$$

The weak law describes **convergence in probability** of the sample mean. It also holds for i.i.d. variables with a finite mean and infinite variance, which requires a different proof.

**Next note** · [[cs70/Course Notes/N24 Continuous Probability Distributions|Note 24 — Continuous Probability Distributions]]
