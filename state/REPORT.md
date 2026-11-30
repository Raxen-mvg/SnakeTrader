# Paper trading report

Updated 2026-11-30 13:34 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,293 | +13.15% | 0 | - | 237 |
| unified | 225,867 | +12.93% | 0 | - | 236 |
| intramonth | 213,091 | +6.54% | 0 | - | 235 |
| oracle | 212,949 | +6.47% | 0 | - | 233 |
| random_hold | 210,619 | +5.31% | 14 | 71% | 1,093 |
| intraweek | 207,440 | +3.72% | 45 | 51% | 4,937 |
| nifty_calls | 206,686 | +3.34% | 3 | 33% | 231 |
| snake_abs_exit_conv | 205,554 | +2.78% | 2 | 50% | 345 |
| snake_abs_exit | 204,639 | +2.32% | 2 | 50% | 345 |
| benchmark_smallcap | 203,262 | +1.63% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,565 | -0.22% | 1 | 100% | 255 |
| snake_abs_conv | 199,377 | -0.31% | 1 | 100% | 255 |
| snake_viper_wild | 196,616 | -1.69% | 17 | 47% | 2,973 |
| snake_anaconda | 192,139 | -3.93% | 3 | 33% | 374 |
| snake_viper_tick | 191,944 | -4.03% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,183 | -15.41% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,716 (-5.14%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +4,850 | +2.40% |
| snake_viper_wild | +3,761 | +1.95% |
| benchmark | +2,853 | +1.28% |
| unified | +2,402 | +1.07% |
| snake_viper_tick | +2,366 | +1.25% |
| intramonth | +1,929 | +0.91% |
| benchmark_smallcap | +1,816 | +0.90% |
| oracle | +1,349 | +0.64% |
| snake_abs_exit | +346 | +0.17% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake_abs_conv | -137 | -0.07% |
| snake_abs | -138 | -0.07% |
| intraweek | -455 | -0.22% |
| random_hold | -746 | -0.35% |
| snake_anaconda | -886 | -0.46% |
| snake_abs_exit_conv | -981 | -0.47% |
| gold | -1,447 | -0.85% |

Average per day so far: benchmark Rs +611, unified Rs +602, intramonth Rs +304, oracle Rs +301, random_hold Rs +247, intraweek Rs +173, nifty_calls Rs +155, snake_abs_exit_conv Rs +139, snake_abs_exit Rs +116, benchmark_smallcap Rs +84, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -11, snake_abs_conv Rs -16, snake_viper_wild Rs -97, snake_anaconda Rs -207, snake_viper_tick Rs -252, snake_nonews Rs -270, snake Rs -289, gold Rs -717

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.