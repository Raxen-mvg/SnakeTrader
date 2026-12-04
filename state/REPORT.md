# Paper trading report

Updated 2026-12-04 14:40 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,967 | +13.48% | 0 | - | 236 |
| benchmark | 224,778 | +12.39% | 0 | - | 237 |
| intramonth | 215,645 | +7.82% | 0 | - | 235 |
| snake_abs_exit | 213,230 | +6.62% | 2 | 50% | 345 |
| oracle | 212,864 | +6.43% | 0 | - | 233 |
| random_hold | 211,191 | +5.60% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 210,677 | +5.34% | 3 | 67% | 414 |
| intraweek | 207,387 | +3.69% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,362 | +1.68% | 0 | - | 237 |
| snake_abs | 201,838 | +0.92% | 1 | 100% | 255 |
| snake_abs_conv | 201,647 | +0.82% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,048 | -0.98% | 19 | 42% | 3,269 |
| snake_anaconda | 193,807 | -3.10% | 3 | 33% | 374 |
| snake_viper_tick | 193,447 | -3.28% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,739 | -15.63% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,410 (-5.30%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,915 | +2.36% |
| snake_abs_exit_conv | +3,241 | +1.56% |
| snake_anaconda | +1,919 | +1.00% |
| snake_abs_conv | +1,676 | +0.84% |
| snake_abs | +1,663 | +0.83% |
| oracle | +873 | +0.41% |
| benchmark | +819 | +0.36% |
| random_hold | +240 | +0.11% |
| unified | +125 | +0.06% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intramonth | -382 | -0.18% |
| intraweek | -415 | -0.20% |
| benchmark_smallcap | -942 | -0.46% |
| gold | -1,644 | -0.96% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -4,083 | -2.07% |
| snake_viper_wild | -4,219 | -2.09% |

Average per day so far: unified Rs +574, benchmark Rs +527, intramonth Rs +333, snake_abs_exit Rs +301, oracle Rs +274, snake_abs_exit_conv Rs +243, random_hold Rs +238, intraweek Rs +157, benchmark_smallcap Rs +78, snake_abs Rs +41, snake_abs_conv Rs +37, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -50, snake_anaconda Rs -147, snake_viper_tick Rs -182, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -665

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.