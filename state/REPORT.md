# Paper trading report

Updated 2026-11-30 13:52 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,239 | +13.12% | 0 | - | 237 |
| unified | 225,941 | +12.97% | 0 | - | 236 |
| intramonth | 213,142 | +6.57% | 0 | - | 235 |
| oracle | 212,717 | +6.36% | 0 | - | 233 |
| random_hold | 210,825 | +5.41% | 14 | 71% | 1,093 |
| intraweek | 207,665 | +3.83% | 45 | 51% | 4,937 |
| nifty_calls | 206,524 | +3.26% | 3 | 33% | 231 |
| snake_abs_exit_conv | 205,786 | +2.89% | 2 | 50% | 345 |
| snake_abs_exit | 204,740 | +2.37% | 2 | 50% | 345 |
| benchmark_smallcap | 203,273 | +1.64% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,535 | -0.23% | 1 | 100% | 255 |
| snake_abs_conv | 199,346 | -0.33% | 1 | 100% | 255 |
| snake_viper_wild | 195,721 | -2.14% | 17 | 47% | 2,973 |
| snake_anaconda | 192,003 | -4.00% | 3 | 33% | 374 |
| snake_viper_tick | 191,081 | -4.46% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,706 | -15.65% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,749 (-5.13%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +4,688 | +2.32% |
| snake_viper_wild | +2,866 | +1.49% |
| benchmark | +2,800 | +1.25% |
| unified | +2,476 | +1.11% |
| intramonth | +1,981 | +0.94% |
| benchmark_smallcap | +1,827 | +0.91% |
| snake_viper_tick | +1,503 | +0.79% |
| oracle | +1,117 | +0.53% |
| snake_abs_exit | +446 | +0.22% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake_abs_conv | -167 | -0.08% |
| snake_abs | -169 | -0.09% |
| intraweek | -230 | -0.11% |
| random_hold | -541 | -0.26% |
| snake_abs_exit_conv | -749 | -0.36% |
| snake_anaconda | -1,021 | -0.53% |
| gold | -1,923 | -1.13% |

Average per day so far: benchmark Rs +610, unified Rs +603, intramonth Rs +306, oracle Rs +296, random_hold Rs +252, intraweek Rs +178, nifty_calls Rs +152, snake_abs_exit_conv Rs +145, snake_abs_exit Rs +119, benchmark_smallcap Rs +84, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -11, snake_abs_conv Rs -16, snake_viper_wild Rs -122, snake_anaconda Rs -210, snake_nonews Rs -270, snake_viper_tick Rs -279, snake Rs -289, gold Rs -728

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.