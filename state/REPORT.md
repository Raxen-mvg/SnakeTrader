# Paper trading report

Updated 2026-12-04 14:37 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,983 | +13.49% | 0 | - | 236 |
| benchmark | 224,755 | +12.38% | 0 | - | 237 |
| intramonth | 215,665 | +7.83% | 0 | - | 235 |
| oracle | 212,870 | +6.43% | 0 | - | 233 |
| snake_abs_exit | 212,733 | +6.37% | 2 | 50% | 345 |
| random_hold | 211,251 | +5.63% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 210,260 | +5.13% | 3 | 67% | 414 |
| intraweek | 207,516 | +3.76% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,306 | +1.65% | 0 | - | 237 |
| snake_abs | 201,482 | +0.74% | 1 | 100% | 255 |
| snake_abs_conv | 201,291 | +0.65% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,688 | -1.16% | 19 | 42% | 3,269 |
| snake_anaconda | 193,455 | -3.27% | 3 | 33% | 374 |
| snake_viper_tick | 193,102 | -3.45% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,756 | -15.62% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,399 (-5.30%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,418 | +2.12% |
| snake_abs_exit_conv | +2,824 | +1.36% |
| snake_anaconda | +1,567 | +0.82% |
| snake_abs_conv | +1,320 | +0.66% |
| snake_abs | +1,307 | +0.65% |
| oracle | +880 | +0.41% |
| benchmark | +796 | +0.35% |
| random_hold | +300 | +0.14% |
| unified | +142 | +0.06% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraweek | -287 | -0.14% |
| intramonth | -362 | -0.17% |
| benchmark_smallcap | -998 | -0.49% |
| gold | -1,628 | -0.95% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -4,428 | -2.24% |
| snake_viper_wild | -4,580 | -2.26% |

Average per day so far: unified Rs +574, benchmark Rs +527, intramonth Rs +333, snake_abs_exit Rs +289, oracle Rs +274, random_hold Rs +239, snake_abs_exit_conv Rs +233, intraweek Rs +160, benchmark_smallcap Rs +77, snake_abs Rs +33, snake_abs_conv Rs +29, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -59, snake_anaconda Rs -156, snake_viper_tick Rs -192, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -665

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.