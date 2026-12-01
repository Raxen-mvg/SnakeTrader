# Paper trading report

Updated 2026-12-01 13:58 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,398 | +13.20% | 0 | - | 236 |
| benchmark | 226,033 | +13.02% | 0 | - | 237 |
| intramonth | 213,367 | +6.68% | 0 | - | 235 |
| oracle | 212,236 | +6.12% | 0 | - | 233 |
| random_hold | 211,326 | +5.66% | 15 | 73% | 1,219 |
| intraweek | 208,548 | +4.27% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,679 | +3.84% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,163 | +3.58% | 3 | 67% | 385 |
| benchmark_smallcap | 204,483 | +2.24% | 0 | - | 237 |
| nifty_calls | 201,531 | +0.77% | 3 | 33% | 231 |
| snake_abs | 200,572 | +0.29% | 1 | 100% | 255 |
| snake_abs_conv | 200,380 | +0.19% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,881 | -0.06% | 17 | 47% | 2,973 |
| snake_viper_tick | 195,169 | -2.42% | 16 | 44% | 2,768 |
| snake_anaconda | 192,643 | -3.68% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,148 | -15.93% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,467 (-5.27%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,251 | +2.17% |
| snake_viper_tick | +4,176 | +2.19% |
| snake_abs_exit | +3,680 | +1.80% |
| snake_abs_exit_conv | +1,980 | +0.96% |
| snake_abs | +1,725 | +0.87% |
| snake_abs_conv | +1,717 | +0.86% |
| benchmark_smallcap | +1,345 | +0.66% |
| snake_anaconda | +1,233 | +0.64% |
| intraweek | +805 | +0.39% |
| random_hold | +787 | +0.37% |
| unified | +232 | +0.10% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intramonth | -33 | -0.02% |
| gold | -247 | -0.15% |
| oracle | -360 | -0.17% |
| benchmark | -497 | -0.22% |
| nifty_calls | -5,985 | -2.88% |

Average per day so far: unified Rs +600, benchmark Rs +592, intramonth Rs +304, oracle Rs +278, random_hold Rs +257, intraweek Rs +194, snake_abs_exit Rs +187, snake_abs_exit_conv Rs +175, benchmark_smallcap Rs +112, nifty_calls Rs +35, snake_abs Rs +14, snake_abs_conv Rs +9, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -3, snake_viper_tick Rs -146, snake_anaconda Rs -189, snake_nonews Rs -264, snake Rs -282, gold Rs -724

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.