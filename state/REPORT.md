# Paper trading report

Updated 2026-12-01 14:43 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,852 | +13.43% | 0 | - | 236 |
| benchmark | 226,798 | +13.40% | 0 | - | 237 |
| intramonth | 213,910 | +6.96% | 0 | - | 235 |
| oracle | 212,517 | +6.26% | 0 | - | 233 |
| random_hold | 211,807 | +5.90% | 15 | 73% | 1,219 |
| intraweek | 208,747 | +4.37% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,748 | +3.87% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,102 | +3.55% | 3 | 67% | 385 |
| benchmark_smallcap | 204,921 | +2.46% | 0 | - | 237 |
| nifty_calls | 204,757 | +2.38% | 3 | 33% | 231 |
| snake_abs | 200,732 | +0.37% | 1 | 100% | 255 |
| snake_abs_conv | 200,532 | +0.27% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,829 | -0.09% | 17 | 47% | 2,973 |
| snake_viper_tick | 195,117 | -2.44% | 16 | 44% | 2,768 |
| snake_anaconda | 192,478 | -3.76% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,789 | -15.61% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,056 (-4.97%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,198 | +2.15% |
| snake_viper_tick | +4,124 | +2.16% |
| snake_abs_exit | +3,749 | +1.84% |
| snake_abs_exit_conv | +1,920 | +0.94% |
| snake_abs | +1,885 | +0.95% |
| snake_abs_conv | +1,870 | +0.94% |
| benchmark_smallcap | +1,782 | +0.88% |
| random_hold | +1,267 | +0.60% |
| snake_anaconda | +1,068 | +0.56% |
| intraweek | +1,004 | +0.48% |
| unified | +686 | +0.30% |
| intramonth | +511 | +0.24% |
| gold | +395 | +0.23% |
| benchmark | +268 | +0.12% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| oracle | -80 | -0.04% |
| nifty_calls | -2,760 | -1.33% |

Average per day so far: unified Rs +610, benchmark Rs +609, intramonth Rs +316, oracle Rs +284, random_hold Rs +268, intraweek Rs +199, snake_abs_exit Rs +189, snake_abs_exit_conv Rs +173, benchmark_smallcap Rs +123, nifty_calls Rs +108, snake_abs Rs +17, snake_abs_conv Rs +13, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -5, snake_viper_tick Rs -148, snake_anaconda Rs -193, snake_nonews Rs -264, snake Rs -282, gold Rs -709

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.