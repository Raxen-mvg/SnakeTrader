# Paper trading report

Updated 2026-11-30 11:30 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,428 | +13.21% | 0 | - | 236 |
| benchmark | 225,505 | +12.75% | 0 | - | 237 |
| intramonth | 213,678 | +6.84% | 0 | - | 235 |
| oracle | 213,016 | +6.51% | 0 | - | 233 |
| random_hold | 210,389 | +5.19% | 14 | 71% | 1,093 |
| intraweek | 207,088 | +3.54% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 205,780 | +2.89% | 2 | 50% | 345 |
| snake_abs_exit | 205,250 | +2.62% | 2 | 50% | 345 |
| benchmark_smallcap | 203,284 | +1.64% | 0 | - | 237 |
| nifty_calls | 202,380 | +1.19% | 3 | 33% | 231 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,824 | -0.09% | 1 | 100% | 255 |
| snake_abs_conv | 199,636 | -0.18% | 1 | 100% | 255 |
| snake_viper_wild | 196,322 | -1.84% | 17 | 47% | 2,973 |
| snake_anaconda | 192,525 | -3.74% | 3 | 33% | 374 |
| snake_viper_tick | 191,673 | -4.16% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,561 | -15.22% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,883 (-5.06%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,467 | +1.80% |
| unified | +2,963 | +1.33% |
| intramonth | +2,517 | +1.19% |
| snake_viper_tick | +2,096 | +1.10% |
| benchmark | +2,066 | +0.92% |
| benchmark_smallcap | +1,838 | +0.91% |
| oracle | +1,416 | +0.67% |
| snake_abs_exit | +957 | +0.47% |
| nifty_calls | +544 | +0.27% |
| snake_abs_conv | +123 | +0.06% |
| snake_abs | +120 | +0.06% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_anaconda | -500 | -0.26% |
| snake_abs_exit_conv | -755 | -0.37% |
| intraweek | -808 | -0.39% |
| random_hold | -977 | -0.46% |
| gold | -1,069 | -0.63% |

Average per day so far: unified Rs +615, benchmark Rs +593, intramonth Rs +318, oracle Rs +303, random_hold Rs +242, intraweek Rs +165, snake_abs_exit_conv Rs +144, snake_abs_exit Rs +131, benchmark_smallcap Rs +84, nifty_calls Rs +55, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -4, snake_abs_conv Rs -9, snake_viper_wild Rs -105, snake_anaconda Rs -197, snake_viper_tick Rs -260, snake_nonews Rs -270, snake Rs -289, gold Rs -708

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.