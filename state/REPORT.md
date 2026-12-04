# Paper trading report

Updated 2026-12-04 15:01 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,979 | +13.49% | 0 | - | 236 |
| benchmark | 224,893 | +12.45% | 0 | - | 237 |
| intramonth | 215,766 | +7.88% | 0 | - | 235 |
| snake_abs_exit | 212,989 | +6.50% | 2 | 50% | 345 |
| oracle | 212,737 | +6.37% | 0 | - | 233 |
| random_hold | 210,797 | +5.40% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 210,317 | +5.16% | 3 | 67% | 414 |
| intraweek | 207,569 | +3.79% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,632 | +1.82% | 0 | - | 237 |
| snake_abs | 201,502 | +0.75% | 1 | 100% | 255 |
| snake_abs_conv | 201,314 | +0.66% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,748 | -1.13% | 19 | 42% | 3,269 |
| snake_anaconda | 193,414 | -3.29% | 3 | 33% | 374 |
| snake_viper_tick | 193,152 | -3.42% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,674 | -15.66% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,387 (-5.31%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,674 | +2.24% |
| snake_abs_exit_conv | +2,881 | +1.39% |
| snake_anaconda | +1,527 | +0.80% |
| snake_abs_conv | +1,343 | +0.67% |
| snake_abs | +1,327 | +0.66% |
| benchmark | +933 | +0.42% |
| oracle | +747 | +0.35% |
| unified | +138 | +0.06% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| random_hold | -154 | -0.07% |
| intraweek | -233 | -0.11% |
| intramonth | -261 | -0.12% |
| benchmark_smallcap | -673 | -0.33% |
| gold | -1,710 | -1.00% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -4,378 | -2.22% |
| snake_viper_wild | -4,519 | -2.23% |

Average per day so far: unified Rs +574, benchmark Rs +530, intramonth Rs +335, snake_abs_exit Rs +295, oracle Rs +271, snake_abs_exit_conv Rs +234, random_hold Rs +230, intraweek Rs +161, benchmark_smallcap Rs +84, snake_abs Rs +33, snake_abs_conv Rs +30, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -58, snake_anaconda Rs -157, snake_viper_tick Rs -190, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -667

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.