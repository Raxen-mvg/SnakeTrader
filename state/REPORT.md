# Paper trading report

Updated 2026-11-30 14:01 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,247 | +13.12% | 0 | - | 237 |
| unified | 225,846 | +12.92% | 0 | - | 236 |
| intramonth | 213,095 | +6.55% | 0 | - | 235 |
| oracle | 212,698 | +6.35% | 0 | - | 233 |
| random_hold | 210,683 | +5.34% | 14 | 71% | 1,093 |
| intraweek | 207,498 | +3.75% | 45 | 51% | 4,937 |
| nifty_calls | 206,598 | +3.30% | 3 | 33% | 231 |
| snake_abs_exit_conv | 205,765 | +2.88% | 2 | 50% | 345 |
| snake_abs_exit | 204,757 | +2.38% | 2 | 50% | 345 |
| benchmark_smallcap | 203,295 | +1.65% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,579 | -0.21% | 1 | 100% | 255 |
| snake_abs_conv | 199,392 | -0.30% | 1 | 100% | 255 |
| snake_viper_wild | 195,697 | -2.15% | 17 | 47% | 2,973 |
| snake_anaconda | 192,051 | -3.98% | 3 | 33% | 374 |
| snake_viper_tick | 191,057 | -4.47% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,559 | -15.72% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,696 (-5.15%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +4,762 | +2.36% |
| snake_viper_wild | +2,842 | +1.47% |
| benchmark | +2,808 | +1.26% |
| unified | +2,381 | +1.07% |
| intramonth | +1,933 | +0.92% |
| benchmark_smallcap | +1,850 | +0.92% |
| snake_viper_tick | +1,480 | +0.78% |
| oracle | +1,098 | +0.52% |
| snake_abs_exit | +463 | +0.23% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake_abs_conv | -121 | -0.06% |
| snake_abs | -125 | -0.06% |
| intraweek | -397 | -0.19% |
| random_hold | -683 | -0.32% |
| snake_abs_exit_conv | -770 | -0.37% |
| snake_anaconda | -974 | -0.50% |
| gold | -2,071 | -1.21% |

Average per day so far: benchmark Rs +610, unified Rs +601, intramonth Rs +305, oracle Rs +295, random_hold Rs +248, intraweek Rs +174, nifty_calls Rs +153, snake_abs_exit_conv Rs +144, snake_abs_exit Rs +119, benchmark_smallcap Rs +84, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -10, snake_abs_conv Rs -15, snake_viper_wild Rs -123, snake_anaconda Rs -209, snake_nonews Rs -270, snake_viper_tick Rs -279, snake Rs -289, gold Rs -731

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.