# Paper trading report

Updated 2026-12-04 14:25 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,978 | +13.49% | 0 | - | 236 |
| benchmark | 224,602 | +12.30% | 0 | - | 237 |
| intramonth | 215,642 | +7.82% | 0 | - | 235 |
| oracle | 212,671 | +6.34% | 0 | - | 233 |
| snake_abs_exit | 212,672 | +6.34% | 2 | 50% | 345 |
| random_hold | 211,197 | +5.60% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 209,989 | +5.00% | 3 | 67% | 414 |
| intraweek | 207,292 | +3.65% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,194 | +1.60% | 0 | - | 237 |
| snake_abs | 201,412 | +0.71% | 1 | 100% | 255 |
| snake_abs_conv | 201,222 | +0.61% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 196,807 | -1.60% | 19 | 42% | 3,269 |
| snake_anaconda | 193,321 | -3.34% | 3 | 33% | 374 |
| snake_viper_tick | 192,238 | -3.88% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,805 | -15.60% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,325 (-5.34%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,356 | +2.09% |
| snake_abs_exit_conv | +2,553 | +1.23% |
| snake_anaconda | +1,434 | +0.75% |
| snake_abs_conv | +1,251 | +0.62% |
| snake_abs | +1,236 | +0.62% |
| oracle | +681 | +0.32% |
| benchmark | +643 | +0.29% |
| random_hold | +246 | +0.12% |
| unified | +137 | +0.06% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intramonth | -385 | -0.18% |
| intraweek | -510 | -0.25% |
| benchmark_smallcap | -1,110 | -0.54% |
| gold | -1,578 | -0.93% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -5,292 | -2.68% |
| snake_viper_wild | -5,461 | -2.70% |

Average per day so far: unified Rs +574, benchmark Rs +523, intramonth Rs +333, snake_abs_exit Rs +288, oracle Rs +270, random_hold Rs +238, snake_abs_exit_conv Rs +227, intraweek Rs +155, benchmark_smallcap Rs +74, snake_abs Rs +31, snake_abs_conv Rs +28, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -82, snake_anaconda Rs -159, snake_viper_tick Rs -216, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -664

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.