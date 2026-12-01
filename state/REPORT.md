# Paper trading report

Updated 2026-12-01 13:31 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,476 | +13.24% | 0 | - | 236 |
| benchmark | 226,140 | +13.07% | 0 | - | 237 |
| intramonth | 213,479 | +6.74% | 0 | - | 235 |
| oracle | 211,984 | +5.99% | 0 | - | 233 |
| random_hold | 211,344 | +5.67% | 15 | 73% | 1,219 |
| intraweek | 208,746 | +4.37% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,299 | +3.65% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,946 | +3.47% | 3 | 67% | 385 |
| benchmark_smallcap | 204,640 | +2.32% | 0 | - | 237 |
| nifty_calls | 202,074 | +1.04% | 3 | 33% | 231 |
| snake_abs | 200,490 | +0.24% | 1 | 100% | 255 |
| snake_abs_conv | 200,297 | +0.15% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,442 | -0.78% | 17 | 47% | 2,973 |
| snake_viper_tick | 193,779 | -3.11% | 16 | 44% | 2,768 |
| snake_anaconda | 192,312 | -3.84% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,246 | -15.88% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,519 (-5.24%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +3,300 | +1.62% |
| snake_viper_wild | +2,812 | +1.44% |
| snake_viper_tick | +2,786 | +1.46% |
| snake_abs_exit_conv | +1,764 | +0.86% |
| snake_abs | +1,642 | +0.83% |
| snake_abs_conv | +1,635 | +0.82% |
| benchmark_smallcap | +1,502 | +0.74% |
| intraweek | +1,002 | +0.48% |
| snake_anaconda | +902 | +0.47% |
| random_hold | +805 | +0.38% |
| unified | +310 | +0.14% |
| intramonth | +79 | +0.04% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold | -148 | -0.09% |
| benchmark | -390 | -0.17% |
| oracle | -612 | -0.29% |
| nifty_calls | -5,442 | -2.62% |

Average per day so far: unified Rs +602, benchmark Rs +594, intramonth Rs +306, oracle Rs +272, random_hold Rs +258, intraweek Rs +199, snake_abs_exit Rs +178, snake_abs_exit_conv Rs +169, benchmark_smallcap Rs +116, nifty_calls Rs +47, snake_abs Rs +12, snake_abs_conv Rs +7, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -43, snake_viper_tick Rs -189, snake_anaconda Rs -197, snake_nonews Rs -264, snake Rs -282, gold Rs -722

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.