# Paper trading report

Updated 2026-12-09 14:10 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,421 | +14.21% | 0 | - | 236 |
| benchmark | 226,109 | +13.05% | 0 | - | 237 |
| intramonth | 217,131 | +8.57% | 0 | - | 235 |
| oracle | 215,899 | +7.95% | 1 | 0% | 279 |
| random_hold | 213,019 | +6.51% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,622 | +5.31% | 2 | 50% | 345 |
| intraweek | 208,312 | +4.16% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,184 | +3.59% | 3 | 67% | 414 |
| benchmark_smallcap | 205,717 | +2.86% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,288 | -0.86% | 1 | 100% | 255 |
| snake_abs_conv | 198,121 | -0.94% | 1 | 100% | 255 |
| snake_viper_wild | 194,793 | -2.60% | 19 | 42% | 3,269 |
| snake_anaconda | 191,260 | -4.37% | 3 | 33% | 374 |
| snake_viper_tick | 190,262 | -4.87% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,145 | -13.43% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,127 (-4.44%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,175 | +0.57% |
| benchmark_smallcap | +830 | +0.41% |
| random_hold | +457 | +0.21% |
| gold_trend | +0 | +0.00% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake_abs_conv | -247 | -0.12% |
| snake_abs | -272 | -0.14% |
| unified | -379 | -0.17% |
| intramonth | -405 | -0.19% |
| snake_abs_exit | -408 | -0.19% |
| snake_abs_exit_conv | -467 | -0.23% |
| gold | -543 | -0.31% |
| benchmark | -612 | -0.27% |
| snake_anaconda | -1,023 | -0.53% |
| snake_viper_tick | -1,416 | -0.74% |
| snake_viper_wild | -1,467 | -0.75% |
| oracle | -1,595 | -0.73% |

Average per day so far: unified Rs +568, benchmark Rs +522, intramonth Rs +343, oracle Rs +318, random_hold Rs +260, snake_abs_exit Rs +226, intraweek Rs +166, snake_abs_exit_conv Rs +153, benchmark_smallcap Rs +124, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -36, snake_abs_conv Rs -40, snake_viper_wild Rs -124, snake_anaconda Rs -194, nifty_calls Rs -211, snake_nonews Rs -231, snake Rs -248, snake_viper_tick Rs -250, gold Rs -537

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.