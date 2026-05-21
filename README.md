# Random Variables & Probability Distributions

> Implementing R-style distribution functions (PMF/PDF, CDF, quantile, random sampling) for three probability distributions in Python using scipy.stats — with visualizations of each function's shape.

---

## Problem

Statistical inference, hypothesis testing, and machine learning all depend on understanding probability distributions. This project builds the intuition for three fundamental distributions — Binomial, Normal, and Uniform — by implementing the four core distribution functions from scratch as Python wrappers around `scipy.stats`, then plotting them to make their shapes and relationships concrete.

## Distributions Covered

### Binomial Distribution

Models the number of successes in `n` independent trials, each with probability `p` of success.

| Function | What it computes | Example: Binomial(10, 0.2) |
|---|---|---|
| `dbinom(x, size, prob)` | PMF — P(X = x) | P(X = 2) = **30.2%** |
| `pbinom(q, size, prob)` | CDF — P(X ≤ q) | P(X ≤ 2) = **67.8%** |
| `qbinom(p, size, prob)` | Quantile — smallest x s.t. P(X ≤ x) ≥ p | 90th percentile = **4** |
| `rbinom(n, size, prob)` | Random samples | 2,000 draws from Binomial(10, 0.2) |

### Normal Distribution

The bell curve — the most important distribution in statistics by far.

| Function | What it computes |
|---|---|
| `dnormal(x)` | PDF — probability density at x |
| `pnormal(q)` | CDF — area under curve up to q |
| `qnormal(p)` | Quantile — the value at the p-th percentile |

Plotted over `x ∈ [−5, 5]` to show the symmetric bell shape (PMF), the S-shaped CDF, and the inverse S of the quantile function.

### Uniform Distribution

All values in `[0, 1]` equally likely — a flat PDF and linear CDF.

| Function | What it computes |
|---|---|
| `dunif(x)` | PDF — constant density (= 1) on [0, 1] |
| `punif(q)` | CDF — linear from 0 to 1 |
| `qunif(p)` | Quantile — identity function on [0, 1] |

## Key Takeaways

- **The four function types are consistent** across distributions: d (density/mass) → p (cumulative) → q (inverse CDF) → r (random). Once you know one distribution, the same interface applies to all others.
- **P(X=2) ≠ P(X≤2):** For Binomial(10, 0.2), the probability of *exactly* 2 successes is 30.2%, but the probability of *at most* 2 successes is 67.8% — a fundamental distinction between PMF and CDF.
- **Uniform is the baseline:** Its flat PDF and linear CDF provide the clearest visual reference for understanding how other distributions deviate from uniform randomness.

## Tech Stack

`Python` · `scipy.stats` · `NumPy` · `Matplotlib`

## Run It Locally

```bash
git clone https://github.com/matthewkane-ml/RandomVariables_MTK.git
cd Random_Variables_MTK
pip install -r requirements.txt
jupyter notebook notebook/problems.ipynb
```

Solutions are in `notebook/solutions.ipynb`.

## What I'd Do Next

- Add the **Poisson distribution** (models rare events — number of arrivals per time unit) to complete the common discrete distributions
- Add the **exponential distribution** to complement Poisson (time *between* events follows an exponential)
- Build an interactive widget with `ipywidgets` so parameters (`n`, `p`, `μ`, `σ`) can be slid in real time to see how distribution shapes change

---

**Author:** Matthew Kane — [LinkedIn](https://www.linkedin.com/in/thomas-k-392094410/) · [GitHub portfolio](https://github.com/matthewkane-ml)
