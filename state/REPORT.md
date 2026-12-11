# Paper trading report

Updated 2026-12-11 13:13 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,056 | +13.03% | 0 | - | 237 |
| unified | 221,829 | +10.91% | 0 | - | 236 |
| oracle | 215,853 | +7.93% | 1 | 0% | 279 |
| intramonth | 212,887 | +6.44% | 0 | - | 235 |
| random_hold | 212,634 | +6.32% | 16 | 69% | 1,247 |
| snake_abs_exit | 211,073 | +5.54% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,767 | +3.88% | 3 | 67% | 414 |
| intraweek | 207,572 | +3.79% | 50 | 52% | 5,474 |
| benchmark_smallcap | 203,755 | +1.88% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,316 | -0.34% | 1 | 100% | 255 |
| snake_abs_conv | 199,140 | -0.43% | 1 | 100% | 255 |
| snake_anaconda | 192,695 | -3.65% | 3 | 33% | 374 |
| snake_viper_wild | 192,067 | -3.97% | 19 | 42% | 3,269 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| snake_viper_tick | 187,622 | -6.19% | 18 | 39% | 3,056 |
| gold | 169,709 | -15.14% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,548 (-5.73%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,025 | +1.60% |
| snake_viper_tick | +2,925 | +1.58% |
| benchmark | +1,048 | +0.47% |
| intraweek | +839 | +0.41% |
| random_hold | +82 | +0.04% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_abs_exit | -244 | -0.12% |
| snake_abs_exit_conv | -357 | -0.17% |
| benchmark_smallcap | -874 | -0.43% |
| snake_anaconda | -1,040 | -0.54% |
| snake_abs | -1,124 | -0.56% |
| snake_abs_conv | -1,142 | -0.57% |
| oracle | -1,144 | -0.53% |
| intramonth | -3,626 | -1.68% |
| gold | -3,666 | -2.12% |
| unified | -4,118 | -1.82% |

Average per day so far: benchmark Rs +501, unified Rs +420, oracle Rs +305, intramonth Rs +248, random_hold Rs +243, snake_abs_exit Rs +226, snake_abs_exit_conv Rs +159, intraweek Rs +146, benchmark_smallcap Rs +78, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -14, snake_abs_conv Rs -18, snake_anaconda Rs -155, snake_viper_wild Rs -180, nifty_calls Rs -203, snake_nonews Rs -222, snake Rs -238, snake_viper_tick Rs -302, gold Rs -583

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.