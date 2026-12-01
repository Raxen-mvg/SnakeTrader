# Paper trading report

Updated 2026-12-01 14:31 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,583 | +13.29% | 0 | - | 237 |
| unified | 226,418 | +13.21% | 0 | - | 236 |
| intramonth | 213,381 | +6.69% | 0 | - | 235 |
| oracle | 211,877 | +5.94% | 0 | - | 233 |
| random_hold | 211,211 | +5.61% | 15 | 73% | 1,219 |
| intraweek | 208,306 | +4.15% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,520 | +3.76% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,914 | +3.46% | 3 | 67% | 385 |
| benchmark_smallcap | 204,629 | +2.31% | 0 | - | 237 |
| nifty_calls | 203,679 | +1.84% | 3 | 33% | 231 |
| snake_abs | 200,626 | +0.31% | 1 | 100% | 255 |
| snake_abs_conv | 200,424 | +0.21% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,486 | -0.76% | 17 | 47% | 2,973 |
| snake_viper_tick | 193,820 | -3.09% | 16 | 44% | 2,768 |
| snake_anaconda | 192,092 | -3.95% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,460 | -15.77% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,566 (-5.22%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +3,521 | +1.73% |
| snake_viper_wild | +2,856 | +1.46% |
| snake_viper_tick | +2,828 | +1.48% |
| snake_abs | +1,778 | +0.89% |
| snake_abs_conv | +1,762 | +0.89% |
| snake_abs_exit_conv | +1,731 | +0.84% |
| benchmark_smallcap | +1,491 | +0.73% |
| snake_anaconda | +681 | +0.36% |
| random_hold | +672 | +0.32% |
| intraweek | +562 | +0.27% |
| unified | +252 | +0.11% |
| gold | +66 | +0.04% |
| benchmark | +54 | +0.02% |
| statarb | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intramonth | -19 | -0.01% |
| oracle | -720 | -0.34% |
| nifty_calls | -3,838 | -1.85% |

Average per day so far: benchmark Rs +604, unified Rs +600, intramonth Rs +304, oracle Rs +270, random_hold Rs +255, intraweek Rs +189, snake_abs_exit Rs +183, snake_abs_exit_conv Rs +169, benchmark_smallcap Rs +116, nifty_calls Rs +84, snake_abs Rs +15, snake_abs_conv Rs +10, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -42, snake_viper_tick Rs -187, snake_anaconda Rs -203, snake_nonews Rs -264, snake Rs -282, gold Rs -717

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.