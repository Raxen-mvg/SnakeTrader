# Paper trading report

Updated 2026-11-30 11:46 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,226 | +13.11% | 0 | - | 236 |
| benchmark | 225,367 | +12.68% | 0 | - | 237 |
| intramonth | 213,561 | +6.78% | 0 | - | 235 |
| oracle | 212,357 | +6.18% | 0 | - | 233 |
| random_hold | 210,478 | +5.24% | 14 | 71% | 1,093 |
| intraweek | 206,897 | +3.45% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 206,186 | +3.09% | 2 | 50% | 345 |
| snake_abs_exit | 205,603 | +2.80% | 2 | 50% | 345 |
| benchmark_smallcap | 203,250 | +1.62% | 0 | - | 237 |
| nifty_calls | 201,764 | +0.88% | 3 | 33% | 231 |
| snake_abs | 200,216 | +0.11% | 1 | 100% | 255 |
| snake_abs_conv | 200,038 | +0.02% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 196,029 | -1.99% | 17 | 47% | 2,973 |
| snake_anaconda | 192,971 | -3.52% | 3 | 33% | 374 |
| snake_viper_tick | 191,392 | -4.30% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,496 | -15.25% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,772 (-5.11%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,174 | +1.65% |
| unified | +2,761 | +1.24% |
| intramonth | +2,400 | +1.14% |
| benchmark | +1,928 | +0.86% |
| snake_viper_tick | +1,814 | +0.96% |
| benchmark_smallcap | +1,805 | +0.90% |
| snake_abs_exit | +1,309 | +0.64% |
| oracle | +757 | +0.36% |
| snake_abs_conv | +525 | +0.26% |
| snake_abs | +512 | +0.26% |
| gold_trend | +0 | +0.00% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_anaconda | -54 | -0.03% |
| nifty_calls | -72 | -0.04% |
| snake_abs_exit_conv | -349 | -0.17% |
| random_hold | -888 | -0.42% |
| intraweek | -998 | -0.48% |
| gold | -1,134 | -0.67% |

Average per day so far: unified Rs +610, benchmark Rs +590, intramonth Rs +315, oracle Rs +287, random_hold Rs +244, intraweek Rs +160, snake_abs_exit_conv Rs +155, snake_abs_exit Rs +140, benchmark_smallcap Rs +83, nifty_calls Rs +41, snake_abs Rs +5, snake_abs_conv Rs +1, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -113, snake_anaconda Rs -185, snake_viper_tick Rs -269, snake_nonews Rs -270, snake Rs -289, gold Rs -709

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.