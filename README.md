# FE 535 Project 2 (Update): Bond Portfolio Management and Forward Pricing

Team project for **FE 535 Introduction to Financial Risk Management**, Stevens Institute of Technology, Fall 2026.

This update covers **Questions 1 and 2** of Project 2. All code is in `FE_535_P2.ipynb`, with written answers in markdown cells below the cell they refer to.

| Question | Topic | Points |
|---|---|---|
| 1 | Bond portfolio management: pricing, implied yields, duration, rate shocks, duration targeting | 60 |
| 2 | Forward contracts and no-arbitrage pricing: forward prices, Monte Carlo, replication, arbitrage | 60 |

## Files

| File | Description |
|---|---|
| `FE_535_P2.ipynb` | Source code and results for Questions 1 and 2 |
| `FE535_Bonds_Data.csv` | Course data: auction results for 20 U.S. Treasury securities (2-, 5-, 10- and 30-year, five auction periods from Feb 2018 to Nov 2022) |
| `q1_*.png`, `q2_*.png` | Figures saved by the notebook at 300 dpi |

## Setup

Python 3.10 or newer.

```bash
pip install numpy pandas matplotlib scipy jupyter
jupyter notebook FE_535_P2.ipynb
```

Keep `FE535_Bonds_Data.csv` in the same folder as the notebook (or change `DATA_DIR` in the second cell), then run **Restart → Run All**. Question 2 needs no data, and its simulations use a fixed seed (535), so results are reproducible.

## Question 1: Bond Portfolio Management

All bonds pay semiannual coupons and are priced per $100 of face value:

P(y) = Σᵢ₌₁²ᵀ (c/2)·F / (1 + y/2)ⁱ + F / (1 + y/2)²ᵀ

| Part | Task | Method | Key result |
|---|---|---|---|
| 1.1 | Price all 20 securities | Pricing formula above | Prices match the data on a 45° line (max gap $0.027). All prices are at or below par because the coupon is the auction yield rounded down to the nearest ⅛%. |
| 1.2 | Implied yields from prices | Root-finding on g(y) = P(y) − P₀ with `brentq` | Implied yields match the reported yields (within 0.1 bps). |
| 1.3 | Macaulay duration | PV-weighted average time of cash flows | Duration rises with maturity (about 1.9 for 2-year to 17.6–26.0 for 30-year), and falls when coupons and yields are higher. |
| 1.4 | +50 bps parallel shift (Nov 2022 securities) | First-order Taylor, ΔP ≈ −D_mod·P·Δy, checked against exact repricing | Longer bonds lose more (about 1% for 2-year vs 9% for 30-year). Taylor slightly overstates the drop because of convexity. |
| 1.5 | $100K in the 2- and 5-year notes, target duration 4 and 8 | Solve w₁ + w₂ = 1 and w₁D₁ + w₂D₂ = target | Target 4: about 22% / 78%. Target 8 requires shorting the 2-year (−128% / +228%), since 8 is above both durations. |
| 1.6 | $100K in four securities, target duration 8 | Moore–Penrose pseudoinverse (minimum-norm solution) | About 25% in each security; both constraints hold and all positions are non-zero. |

## Question 2: Forward Contracts and No-Arbitrage Pricing

Parameters: S₀ = $100, r = 5%, d = 2%, σ = 20%. The index follows a risk-neutral GBM.

| Part | Task | Method | Key result |
|---|---|---|---|
| 2.1 | Fair forward price for k = 1–5 years | F₀(k) = S₀e^{(r−d)k} | $103.05 to $116.18, rising with the 3% net cost of carry. Flat at $100 if d = r. |
| 2.2 | Monte Carlo check | 100,000 GBM draws per maturity, boxplots | Simulated means match the forward prices; medians are lower because prices are lognormal (right-skewed). |
| 2.3(a) | Replicate with the index | Buy e^{−d} ≈ 0.980 units with $98.02 borrowed | P&L = S_T − 103.05 |
| 2.3(b) | Use a forward | Long forward at F₀, zero cost today | P&L = S_T − 103.05 |
| 2.3(c) | Long index, short fair forward | Long-short P&L on every simulated path | P&L = 0 on every path (expected P&L and 99% VaR both 0), so the forward must equal S₀e^{(r−d)T}. |
| 2.3(d) | Forward quoted at $105 | Same long-short at the quoted price | Riskless $1.95 profit on every path (VaR 0): an arbitrage that pushes the forward price back toward $103.05. |

99% VaR is defined, as in the handout, as the mean P&L minus the 1st-percentile P&L.

## Team

Christopher Torello, Jinhong Chen, Riccardo Baccelliere
