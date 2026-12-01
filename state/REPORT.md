# Paper trading report

Updated 2026-12-01 13:25 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,407 | +13.20% | 0 | - | 236 |
| benchmark | 226,101 | +13.05% | 0 | - | 237 |
| intramonth | 213,365 | +6.68% | 0 | - | 235 |
| oracle | 212,032 | +6.02% | 0 | - | 233 |
| random_hold | 211,363 | +5.68% | 15 | 73% | 1,219 |
| intraweek | 208,809 | +4.40% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,261 | +3.63% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,910 | +3.46% | 3 | 67% | 385 |
| benchmark_smallcap | 204,551 | +2.27% | 0 | - | 237 |
| nifty_calls | 201,782 | +0.89% | 3 | 33% | 231 |
| snake_abs | 200,431 | +0.21% | 1 | 100% | 255 |
| snake_abs_conv | 200,240 | +0.12% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,442 | -0.78% | 17 | 47% | 2,973 |
| snake_viper_tick | 193,779 | -3.11% | 16 | 44% | 2,768 |
| snake_anaconda | 192,267 | -3.87% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,131 | -15.93% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,470 (-5.26%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +3,262 | +1.60% |
| snake_viper_wild | +2,812 | +1.44% |
| snake_viper_tick | +2,786 | +1.46% |
| snake_abs_exit_conv | +1,728 | +0.84% |
| snake_abs | +1,583 | +0.80% |
| snake_abs_conv | +1,578 | +0.79% |
| benchmark_smallcap | +1,412 | +0.69% |
| intraweek | +1,065 | +0.51% |
| snake_anaconda | +857 | +0.45% |
| random_hold | +824 | +0.39% |
| unified | +241 | +0.11% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intramonth | -34 | -0.02% |
| gold | -263 | -0.16% |
| benchmark | -428 | -0.19% |
| oracle | -565 | -0.27% |
| nifty_calls | -5,735 | -2.76% |

Average per day so far: unified Rs +600, benchmark Rs +593, intramonth Rs +304, oracle Rs +273, random_hold Rs +258, intraweek Rs +200, snake_abs_exit Rs +177, snake_abs_exit_conv Rs +169, benchmark_smallcap Rs +114, nifty_calls Rs +40, snake_abs Rs +10, snake_abs_conv Rs +6, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -43, snake_viper_tick Rs -189, snake_anaconda Rs -198, snake_nonews Rs -264, snake Rs -282, gold Rs -724

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.