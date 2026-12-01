# Paper trading report

Updated 2026-12-01 15:13 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,912 | +13.46% | 0 | - | 237 |
| unified | 226,788 | +13.39% | 0 | - | 236 |
| intramonth | 213,921 | +6.96% | 0 | - | 235 |
| oracle | 213,184 | +6.59% | 0 | - | 233 |
| random_hold | 211,889 | +5.95% | 15 | 73% | 1,219 |
| intraweek | 208,444 | +4.22% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,913 | +3.96% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,161 | +3.58% | 3 | 67% | 385 |
| nifty_calls | 205,466 | +2.73% | 3 | 33% | 231 |
| benchmark_smallcap | 204,842 | +2.42% | 0 | - | 237 |
| snake_viper_wild | 201,021 | +0.51% | 17 | 47% | 2,973 |
| snake_abs | 200,895 | +0.45% | 1 | 100% | 255 |
| snake_abs_conv | 200,693 | +0.35% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_tick | 196,266 | -1.87% | 16 | 44% | 2,768 |
| snake_anaconda | 192,712 | -3.64% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,854 | -15.57% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,206 (-4.90%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +5,391 | +2.76% |
| snake_viper_tick | +5,273 | +2.76% |
| snake_abs_exit | +3,914 | +1.92% |
| snake_abs | +2,048 | +1.03% |
| snake_abs_conv | +2,031 | +1.02% |
| snake_abs_exit_conv | +1,979 | +0.96% |
| benchmark_smallcap | +1,704 | +0.84% |
| random_hold | +1,350 | +0.64% |
| snake_anaconda | +1,302 | +0.68% |
| intraweek | +701 | +0.34% |
| unified | +622 | +0.28% |
| oracle | +588 | +0.28% |
| intramonth | +521 | +0.24% |
| gold | +460 | +0.27% |
| benchmark | +382 | +0.17% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | -2,050 | -0.99% |

Average per day so far: benchmark Rs +612, unified Rs +609, intramonth Rs +316, oracle Rs +300, random_hold Rs +270, snake_abs_exit Rs +193, intraweek Rs +192, snake_abs_exit_conv Rs +175, nifty_calls Rs +124, benchmark_smallcap Rs +121, snake_viper_wild Rs +28, snake_abs Rs +21, snake_abs_conv Rs +17, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_tick Rs -113, snake_anaconda Rs -187, snake_nonews Rs -264, snake Rs -282, gold Rs -708

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.