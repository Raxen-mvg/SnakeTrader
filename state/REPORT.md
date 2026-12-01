# Paper trading report

Updated 2026-12-01 13:16 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,399 | +13.20% | 0 | - | 236 |
| benchmark | 226,109 | +13.05% | 0 | - | 237 |
| intramonth | 213,378 | +6.69% | 0 | - | 235 |
| oracle | 212,497 | +6.25% | 0 | - | 233 |
| random_hold | 211,442 | +5.72% | 15 | 73% | 1,219 |
| intraweek | 208,933 | +4.47% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,608 | +3.80% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,238 | +3.62% | 3 | 67% | 385 |
| benchmark_smallcap | 204,551 | +2.27% | 0 | - | 237 |
| nifty_calls | 201,809 | +0.91% | 3 | 33% | 231 |
| snake_abs | 200,816 | +0.41% | 1 | 100% | 255 |
| snake_abs_conv | 200,625 | +0.31% | 1 | 100% | 255 |
| snake_viper_wild | 200,004 | +0.00% | 17 | 47% | 2,973 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_tick | 195,292 | -2.35% | 16 | 44% | 2,768 |
| snake_anaconda | 192,805 | -3.60% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,213 | -15.89% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,581 (-5.21%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,374 | +2.24% |
| snake_viper_tick | +4,300 | +2.25% |
| snake_abs_exit | +3,609 | +1.77% |
| snake_abs_exit_conv | +2,056 | +1.00% |
| snake_abs | +1,969 | +0.99% |
| snake_abs_conv | +1,962 | +0.99% |
| benchmark_smallcap | +1,412 | +0.69% |
| snake_anaconda | +1,395 | +0.73% |
| intraweek | +1,190 | +0.57% |
| random_hold | +903 | +0.43% |
| unified | +233 | +0.10% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intramonth | -22 | -0.01% |
| oracle | -99 | -0.05% |
| gold | -181 | -0.11% |
| benchmark | -421 | -0.19% |
| nifty_calls | -5,707 | -2.75% |

Average per day so far: unified Rs +600, benchmark Rs +593, intramonth Rs +304, oracle Rs +284, random_hold Rs +260, intraweek Rs +203, snake_abs_exit Rs +186, snake_abs_exit_conv Rs +177, benchmark_smallcap Rs +114, nifty_calls Rs +41, snake_abs Rs +19, snake_abs_conv Rs +15, snake_viper_wild Rs +0, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_tick Rs -143, snake_anaconda Rs -184, snake_nonews Rs -264, snake Rs -282, gold Rs -722

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.