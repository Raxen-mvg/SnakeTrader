# Paper trading report

Updated 2026-12-01 10:28 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,435 | +13.22% | 0 | - | 236 |
| benchmark | 226,308 | +13.15% | 0 | - | 237 |
| intramonth | 213,457 | +6.73% | 0 | - | 235 |
| oracle | 212,690 | +6.34% | 0 | - | 233 |
| random_hold | 211,166 | +5.58% | 15 | 73% | 1,219 |
| intraweek | 208,386 | +4.19% | 45 | 51% | 4,937 |
| snake_abs_exit | 206,302 | +3.15% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,278 | +3.14% | 3 | 67% | 385 |
| benchmark_smallcap | 204,685 | +2.34% | 0 | - | 237 |
| nifty_calls | 202,981 | +1.49% | 3 | 33% | 231 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,951 | -0.02% | 1 | 100% | 255 |
| snake_abs_conv | 199,762 | -0.12% | 1 | 100% | 255 |
| snake_viper_wild | 198,644 | -0.68% | 17 | 47% | 2,973 |
| snake_viper_tick | 193,971 | -3.02% | 16 | 44% | 2,768 |
| snake_anaconda | 191,901 | -4.05% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,441 | -16.28% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,630 (-5.19%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,013 | +1.54% |
| snake_viper_tick | +2,978 | +1.56% |
| snake_abs_exit | +2,303 | +1.13% |
| benchmark_smallcap | +1,547 | +0.76% |
| snake_abs | +1,104 | +0.56% |
| snake_abs_conv | +1,100 | +0.55% |
| snake_abs_exit_conv | +1,096 | +0.53% |
| intraweek | +643 | +0.31% |
| random_hold | +627 | +0.30% |
| snake_anaconda | +491 | +0.26% |
| unified | +269 | +0.12% |
| oracle | +94 | +0.04% |
| intramonth | +57 | +0.03% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| benchmark | -222 | -0.10% |
| gold | -954 | -0.57% |
| nifty_calls | -4,535 | -2.19% |

Average per day so far: unified Rs +601, benchmark Rs +598, intramonth Rs +306, oracle Rs +288, random_hold Rs +254, intraweek Rs +191, snake_abs_exit Rs +154, snake_abs_exit_conv Rs +153, benchmark_smallcap Rs +117, nifty_calls Rs +68, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -1, snake_abs_conv Rs -6, snake_viper_wild Rs -38, snake_viper_tick Rs -183, snake_anaconda Rs -208, snake_nonews Rs -264, snake Rs -282, gold Rs -740

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.