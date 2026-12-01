# Paper trading report

Updated 2026-12-01 10:46 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,307 | +13.15% | 0 | - | 236 |
| benchmark | 226,239 | +13.12% | 0 | - | 237 |
| intramonth | 213,706 | +6.85% | 0 | - | 235 |
| oracle | 213,085 | +6.54% | 0 | - | 233 |
| random_hold | 211,264 | +5.63% | 15 | 73% | 1,219 |
| intraweek | 208,351 | +4.18% | 45 | 51% | 4,937 |
| snake_abs_exit | 206,588 | +3.29% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,516 | +3.26% | 3 | 67% | 385 |
| benchmark_smallcap | 204,820 | +2.41% | 0 | - | 237 |
| nifty_calls | 203,105 | +1.55% | 3 | 33% | 231 |
| snake_abs | 200,067 | +0.03% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs_conv | 199,876 | -0.06% | 1 | 100% | 255 |
| snake_viper_wild | 199,738 | -0.13% | 17 | 47% | 2,973 |
| snake_viper_tick | 195,031 | -2.48% | 16 | 44% | 2,768 |
| snake_anaconda | 192,242 | -3.88% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,161 | -16.42% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,755 (-5.12%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,107 | +2.10% |
| snake_viper_tick | +4,038 | +2.11% |
| snake_abs_exit | +2,589 | +1.27% |
| benchmark_smallcap | +1,681 | +0.83% |
| snake_abs_exit_conv | +1,333 | +0.65% |
| snake_abs | +1,219 | +0.61% |
| snake_abs_conv | +1,213 | +0.61% |
| snake_anaconda | +832 | +0.43% |
| random_hold | +725 | +0.34% |
| intraweek | +608 | +0.29% |
| oracle | +488 | +0.23% |
| intramonth | +306 | +0.14% |
| unified | +141 | +0.06% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| benchmark | -291 | -0.13% |
| gold | -1,233 | -0.73% |
| nifty_calls | -4,411 | -2.13% |

Average per day so far: unified Rs +598, benchmark Rs +596, intramonth Rs +311, oracle Rs +297, random_hold Rs +256, intraweek Rs +190, snake_abs_exit Rs +161, snake_abs_exit_conv Rs +159, benchmark_smallcap Rs +120, nifty_calls Rs +71, snake_abs Rs +2, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs_conv Rs -3, snake_viper_wild Rs -7, snake_viper_tick Rs -151, snake_anaconda Rs -199, snake_nonews Rs -264, snake Rs -282, gold Rs -746

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.