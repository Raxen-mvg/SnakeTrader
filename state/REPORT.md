# Paper trading report

Updated 2026-11-30 15:19 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,507 | +13.25% | 0 | - | 237 |
| unified | 226,062 | +13.03% | 0 | - | 236 |
| intramonth | 213,330 | +6.67% | 0 | - | 235 |
| oracle | 211,818 | +5.91% | 0 | - | 233 |
| random_hold | 210,206 | +5.10% | 14 | 71% | 1,093 |
| nifty_calls | 207,516 | +3.76% | 3 | 33% | 231 |
| intraweek | 206,754 | +3.38% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 204,810 | +2.40% | 2 | 50% | 345 |
| snake_abs_exit | 203,843 | +1.92% | 2 | 50% | 345 |
| benchmark_smallcap | 202,735 | +1.37% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,612 | -0.69% | 1 | 100% | 255 |
| snake_abs_conv | 198,424 | -0.79% | 1 | 100% | 255 |
| snake_viper_wild | 195,300 | -2.35% | 17 | 47% | 2,973 |
| snake_anaconda | 191,226 | -4.39% | 3 | 33% | 374 |
| snake_viper_tick | 190,672 | -4.66% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,378 | -15.81% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,330 (-5.33%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +5,680 | +2.81% |
| benchmark | +3,068 | +1.37% |
| unified | +2,597 | +1.16% |
| snake_viper_wild | +2,445 | +1.27% |
| intramonth | +2,168 | +1.03% |
| benchmark_smallcap | +1,289 | +0.64% |
| snake_viper_tick | +1,094 | +0.58% |
| oracle | +218 | +0.10% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_abs_exit | -451 | -0.22% |
| snake_abs_conv | -1,089 | -0.55% |
| snake_abs | -1,092 | -0.55% |
| intraweek | -1,142 | -0.55% |
| random_hold | -1,159 | -0.55% |
| snake_abs_exit_conv | -1,725 | -0.83% |
| snake_anaconda | -1,799 | -0.93% |
| gold | -2,252 | -1.32% |

Average per day so far: benchmark Rs +616, unified Rs +606, intramonth Rs +310, oracle Rs +275, random_hold Rs +237, nifty_calls Rs +175, intraweek Rs +157, snake_abs_exit_conv Rs +120, snake_abs_exit Rs +96, benchmark_smallcap Rs +70, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -34, snake_abs_conv Rs -39, snake_viper_wild Rs -134, snake_anaconda Rs -231, snake_nonews Rs -270, snake Rs -289, snake_viper_tick Rs -291, gold Rs -735

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.