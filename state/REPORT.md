# Paper trading report

Updated 2026-12-04 12:19 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,809 | +13.40% | 0 | - | 236 |
| benchmark | 224,396 | +12.20% | 0 | - | 237 |
| intramonth | 215,976 | +7.99% | 0 | - | 235 |
| snake_abs_exit | 212,397 | +6.20% | 2 | 50% | 345 |
| oracle | 212,393 | +6.20% | 0 | - | 233 |
| random_hold | 211,958 | +5.98% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 209,581 | +4.79% | 3 | 67% | 414 |
| intraweek | 208,264 | +4.13% | 45 | 51% | 4,937 |
| benchmark_smallcap | 202,780 | +1.39% | 0 | - | 237 |
| snake_abs | 200,589 | +0.29% | 1 | 100% | 255 |
| snake_abs_conv | 200,399 | +0.20% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,131 | -0.93% | 19 | 42% | 3,269 |
| snake_viper_tick | 193,508 | -3.25% | 18 | 39% | 3,056 |
| snake_anaconda | 192,721 | -3.64% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,101 | -15.45% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,361 (-5.32%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,082 | +1.96% |
| snake_abs_exit_conv | +2,145 | +1.03% |
| random_hold | +1,007 | +0.48% |
| snake_anaconda | +834 | +0.43% |
| intraweek | +461 | +0.22% |
| benchmark | +436 | +0.20% |
| snake_abs_conv | +428 | +0.21% |
| snake_abs | +414 | +0.21% |
| oracle | +403 | +0.19% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| unified | -32 | -0.01% |
| intramonth | -51 | -0.02% |
| gold | -1,282 | -0.75% |
| benchmark_smallcap | -1,525 | -0.75% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -4,021 | -2.04% |
| snake_viper_wild | -4,136 | -2.04% |

Average per day so far: unified Rs +570, benchmark Rs +519, intramonth Rs +340, snake_abs_exit Rs +282, oracle Rs +264, random_hold Rs +254, snake_abs_exit_conv Rs +218, intraweek Rs +176, benchmark_smallcap Rs +65, snake_abs Rs +13, snake_abs_conv Rs +9, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -48, snake_anaconda Rs -173, snake_viper_tick Rs -180, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -657

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.