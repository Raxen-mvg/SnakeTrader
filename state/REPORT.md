# Paper trading report

Updated 2026-11-30 12:25 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 225,994 | +13.00% | 0 | - | 236 |
| benchmark | 225,818 | +12.91% | 0 | - | 237 |
| intramonth | 213,244 | +6.62% | 0 | - | 235 |
| oracle | 212,194 | +6.10% | 0 | - | 233 |
| random_hold | 210,884 | +5.44% | 14 | 71% | 1,093 |
| intraweek | 207,044 | +3.52% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 205,997 | +3.00% | 2 | 50% | 345 |
| snake_abs_exit | 205,494 | +2.75% | 2 | 50% | 345 |
| nifty_calls | 204,193 | +2.10% | 3 | 33% | 231 |
| benchmark_smallcap | 203,105 | +1.55% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,873 | -0.06% | 1 | 100% | 255 |
| snake_abs_conv | 199,699 | -0.15% | 1 | 100% | 255 |
| snake_viper_wild | 195,719 | -2.14% | 17 | 47% | 2,973 |
| snake_anaconda | 192,635 | -3.68% | 3 | 33% | 374 |
| snake_viper_tick | 191,088 | -4.46% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,233 | -15.38% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,693 (-5.15%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +2,864 | +1.49% |
| unified | +2,528 | +1.13% |
| benchmark | +2,379 | +1.06% |
| nifty_calls | +2,357 | +1.17% |
| intramonth | +2,082 | +0.99% |
| benchmark_smallcap | +1,659 | +0.82% |
| snake_viper_tick | +1,510 | +0.80% |
| snake_abs_exit | +1,200 | +0.59% |
| oracle | +594 | +0.28% |
| snake_abs_conv | +186 | +0.09% |
| snake_abs | +169 | +0.09% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_anaconda | -389 | -0.20% |
| random_hold | -482 | -0.23% |
| snake_abs_exit_conv | -538 | -0.26% |
| intraweek | -851 | -0.41% |
| gold | -1,397 | -0.82% |

Average per day so far: unified Rs +605, benchmark Rs +600, intramonth Rs +308, oracle Rs +284, random_hold Rs +253, intraweek Rs +164, snake_abs_exit_conv Rs +150, snake_abs_exit Rs +137, nifty_calls Rs +98, benchmark_smallcap Rs +80, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -3, snake_abs_conv Rs -8, snake_viper_wild Rs -122, snake_anaconda Rs -194, snake_nonews Rs -270, snake_viper_tick Rs -278, snake Rs -289, gold Rs -716

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.