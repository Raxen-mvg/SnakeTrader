# Paper trading report

Updated 2026-12-04 14:01 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,864 | +13.43% | 0 | - | 236 |
| benchmark | 224,946 | +12.47% | 0 | - | 237 |
| intramonth | 215,473 | +7.74% | 0 | - | 235 |
| snake_abs_exit | 213,305 | +6.65% | 2 | 50% | 345 |
| oracle | 212,718 | +6.36% | 0 | - | 233 |
| random_hold | 211,703 | +5.85% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 210,677 | +5.34% | 3 | 67% | 414 |
| intraweek | 207,775 | +3.89% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,239 | +1.62% | 0 | - | 237 |
| snake_abs | 201,948 | +0.97% | 1 | 100% | 255 |
| snake_abs_conv | 201,760 | +0.88% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 196,969 | -1.51% | 19 | 42% | 3,269 |
| snake_anaconda | 194,521 | -2.74% | 3 | 33% | 374 |
| snake_viper_tick | 192,396 | -3.80% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,052 | -15.47% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,403 (-5.30%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,989 | +2.40% |
| snake_abs_exit_conv | +3,241 | +1.56% |
| snake_anaconda | +2,633 | +1.37% |
| snake_abs_conv | +1,789 | +0.90% |
| snake_abs | +1,773 | +0.89% |
| benchmark | +987 | +0.44% |
| random_hold | +752 | +0.36% |
| oracle | +728 | +0.34% |
| unified | +23 | +0.01% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraweek | -27 | -0.01% |
| intramonth | -554 | -0.26% |
| benchmark_smallcap | -1,065 | -0.52% |
| gold | -1,332 | -0.78% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -5,133 | -2.60% |
| snake_viper_wild | -5,298 | -2.62% |

Average per day so far: unified Rs +572, benchmark Rs +531, intramonth Rs +329, snake_abs_exit Rs +302, oracle Rs +271, random_hold Rs +249, snake_abs_exit_conv Rs +243, intraweek Rs +165, benchmark_smallcap Rs +75, snake_abs Rs +43, snake_abs_conv Rs +40, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -78, snake_anaconda Rs -130, snake_viper_tick Rs -211, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -658

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.