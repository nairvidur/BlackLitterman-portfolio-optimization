# Black-Litterman Portfolio Optimization — DJIA

**Quantitative Portfolio Management | Stevens Institute of Technology**  
**Author:** Vidur Nair

---

## Overview

Implementation of the Black-Litterman portfolio optimization model on the 30 DJIA stocks, replicating the classic He & Litterman (1999) framework. The model blends market equilibrium returns with three subjective investor views to produce a posterior return estimate used for portfolio construction.

---

## What is Black-Litterman?

Traditional mean-variance optimization is highly sensitive to expected return estimates — small changes produce wildly different portfolios. Black-Litterman solves this by:

1. Starting from **market equilibrium returns** (implied by market cap weights via reverse optimization)
2. Allowing investors to express **subjective views** on specific stocks or portfolios
3. **Blending** the two using Bayesian inference to produce a stable posterior return estimate

---

## Views Implemented

| View | Type | Description | Expected Return |
|------|------|-------------|----------------|
| View 1 | Absolute | MRK (Merck) will return | 10.0% |
| View 2 | Relative | JNJ outperforms PG | 3.0% |
| View 3 | Portfolio-weighted | GE+HD basket outperforms GM+WMT+XOM | 1.5% |

---

## Methodology

| Parameter | Value |
|-----------|-------|
| Universe | 30 DJIA stocks |
| Covariance matrix | 30×30 from He & Litterman (1999) |
| tau (prior uncertainty) | 0.05 |
| Omega construction | 1/confidence × CF (confidence-scaled) |
| Confidence levels | 50%, 65%, 30% for Views 1, 2, 3 |
| Reference | He & Litterman (1999) |

### Core Formula
```
M     = inv(inv(τΣ) + P'Ω⁻¹P)
μ_BL  = M * (inv(τΣ)·π + P'Ω⁻¹Q)
```

Where:
- **Σ** = covariance matrix
- **π** = implied equilibrium returns
- **P** = view matrix (k × n)
- **Q** = view returns (k × 1)
- **Ω** = view uncertainty matrix (k × k)

---

## Results

Posterior BL returns closely match He & Litterman (1999) Table 4. Sample output:

| Ticker | Implied Equilibrium | BL Posterior |
|--------|-------------------|--------------|
| MSFT | 20.41% | 20.37% |
| INTC | 18.70% | 18.67% |
| JPM | 16.46% | 16.43% |
| MRK | 9.22% | 9.05% |

Views pull MRK's return toward the 10% absolute view while relative views shift JNJ vs PG and the GE/HD vs GM/WMT/XOM spread.

---

## Setup

```bash
git clone https://github.com/nairvidur/black-litterman-djia
cd black-litterman-djia
pip install numpy pandas cvxpy yfinance
jupyter notebook BlackLitterman.ipynb
```

---

## File Structure

```
├── BlackLitterman.ipynb    # Main notebook — full BL implementation
└── README.md               # This file
```

---

## References

1. He, G. & Litterman, R. (1999). The Intuition Behind Black-Litterman Model Portfolios. *Goldman Sachs Investment Management.*
2. Black, F. & Litterman, R. (1992). Global Portfolio Optimization. *Financial Analysts Journal.*
