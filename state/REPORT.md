# Paper trading report

Updated 2026-12-01 12:43 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,385 | +13.19% | 0 | - | 237 |
| unified | 226,076 | +13.04% | 0 | - | 236 |
| intramonth | 213,064 | +6.53% | 0 | - | 235 |
| oracle | 212,645 | +6.32% | 0 | - | 233 |
| random_hold | 211,487 | +5.74% | 15 | 73% | 1,219 |
| intraweek | 208,739 | +4.37% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,241 | +3.62% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,743 | +3.37% | 3 | 67% | 385 |
| benchmark_smallcap | 204,674 | +2.34% | 0 | - | 237 |
| nifty_calls | 204,244 | +2.12% | 3 | 33% | 231 |
| snake_abs | 200,104 | +0.05% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs_conv | 199,909 | -0.05% | 1 | 100% | 255 |
| snake_viper_wild | 199,896 | -0.05% | 17 | 47% | 2,973 |
| snake_viper_tick | 195,186 | -2.41% | 16 | 44% | 2,768 |
| snake_anaconda | 192,175 | -3.91% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,638 | -16.18% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,690 (-5.15%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,266 | +2.18% |
| snake_viper_tick | +4,193 | +2.19% |
| snake_abs_exit | +3,242 | +1.59% |
| snake_abs_exit_conv | +1,561 | +0.76% |
| benchmark_smallcap | +1,536 | +0.76% |
| snake_abs | +1,256 | +0.63% |
| snake_abs_conv | +1,246 | +0.63% |
| intraweek | +996 | +0.48% |
| random_hold | +948 | +0.45% |
| snake_anaconda | +765 | +0.40% |
| oracle | +48 | +0.02% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| unified | -90 | -0.04% |
| benchmark | -145 | -0.06% |
| intramonth | -336 | -0.16% |
| gold | -756 | -0.45% |
| nifty_calls | -3,272 | -1.58% |

Average per day so far: benchmark Rs +600, unified Rs +593, intramonth Rs +297, oracle Rs +287, random_hold Rs +261, intraweek Rs +199, snake_abs_exit Rs +177, snake_abs_exit_conv Rs +164, benchmark_smallcap Rs +117, nifty_calls Rs +96, snake_abs Rs +2, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs_conv Rs -2, snake_viper_wild Rs -3, snake_viper_tick Rs -146, snake_anaconda Rs -201, snake_nonews Rs -264, snake Rs -282, gold Rs -736

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.