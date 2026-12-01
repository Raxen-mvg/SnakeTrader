# Paper trading report

Updated 2026-12-01 14:19 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,423 | +13.21% | 0 | - | 236 |
| benchmark | 226,262 | +13.13% | 0 | - | 237 |
| intramonth | 213,445 | +6.72% | 0 | - | 235 |
| oracle | 211,883 | +5.94% | 0 | - | 233 |
| random_hold | 211,330 | +5.67% | 15 | 73% | 1,219 |
| intraweek | 208,320 | +4.16% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,387 | +3.69% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,826 | +3.41% | 3 | 67% | 385 |
| benchmark_smallcap | 204,483 | +2.24% | 0 | - | 237 |
| nifty_calls | 201,992 | +1.00% | 3 | 33% | 231 |
| snake_abs | 200,637 | +0.32% | 1 | 100% | 255 |
| snake_abs_conv | 200,434 | +0.22% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,414 | -0.79% | 17 | 47% | 2,973 |
| snake_viper_tick | 193,750 | -3.12% | 16 | 44% | 2,768 |
| snake_anaconda | 192,027 | -3.99% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,443 | -15.78% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,438 (-5.28%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +3,388 | +1.66% |
| snake_viper_wild | +2,784 | +1.42% |
| snake_viper_tick | +2,757 | +1.44% |
| snake_abs | +1,789 | +0.90% |
| snake_abs_conv | +1,771 | +0.89% |
| snake_abs_exit_conv | +1,644 | +0.80% |
| benchmark_smallcap | +1,345 | +0.66% |
| random_hold | +791 | +0.38% |
| snake_anaconda | +616 | +0.32% |
| intraweek | +577 | +0.28% |
| unified | +257 | +0.11% |
| gold | +49 | +0.03% |
| intramonth | +45 | +0.02% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| benchmark | -268 | -0.12% |
| oracle | -714 | -0.34% |
| nifty_calls | -5,524 | -2.66% |

Average per day so far: unified Rs +601, benchmark Rs +597, intramonth Rs +306, oracle Rs +270, random_hold Rs +258, intraweek Rs +189, snake_abs_exit Rs +180, snake_abs_exit_conv Rs +166, benchmark_smallcap Rs +112, nifty_calls Rs +45, snake_abs Rs +15, snake_abs_conv Rs +11, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -44, snake_viper_tick Rs -189, snake_anaconda Rs -204, snake_nonews Rs -264, snake Rs -282, gold Rs -717

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.