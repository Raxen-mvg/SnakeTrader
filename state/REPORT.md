# Paper trading report

Updated 2026-12-04 12:43 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,221 | +13.61% | 0 | - | 236 |
| benchmark | 224,510 | +12.26% | 0 | - | 237 |
| intramonth | 215,929 | +7.96% | 0 | - | 235 |
| oracle | 212,753 | +6.38% | 0 | - | 233 |
| snake_abs_exit | 212,715 | +6.36% | 2 | 50% | 345 |
| random_hold | 211,787 | +5.89% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 209,888 | +4.94% | 3 | 67% | 414 |
| intraweek | 207,995 | +4.00% | 45 | 51% | 4,937 |
| benchmark_smallcap | 202,858 | +1.43% | 0 | - | 237 |
| snake_abs | 200,805 | +0.40% | 1 | 100% | 255 |
| snake_abs_conv | 200,622 | +0.31% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,965 | -1.02% | 19 | 42% | 3,269 |
| snake_viper_tick | 193,346 | -3.33% | 18 | 39% | 3,056 |
| snake_anaconda | 193,114 | -3.44% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,641 | -15.68% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,485 (-5.26%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,400 | +2.11% |
| snake_abs_exit_conv | +2,452 | +1.18% |
| snake_anaconda | +1,227 | +0.64% |
| random_hold | +836 | +0.40% |
| oracle | +763 | +0.36% |
| snake_abs_conv | +651 | +0.33% |
| snake_abs | +630 | +0.32% |
| benchmark | +551 | +0.25% |
| unified | +380 | +0.17% |
| intraweek | +193 | +0.09% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intramonth | -98 | -0.04% |
| benchmark_smallcap | -1,446 | -0.71% |
| gold | -1,743 | -1.02% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -4,184 | -2.12% |
| snake_viper_wild | -4,303 | -2.13% |

Average per day so far: unified Rs +579, benchmark Rs +521, intramonth Rs +339, snake_abs_exit Rs +289, oracle Rs +271, random_hold Rs +251, snake_abs_exit_conv Rs +225, intraweek Rs +170, benchmark_smallcap Rs +66, snake_abs Rs +18, snake_abs_conv Rs +14, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -52, snake_anaconda Rs -164, snake_viper_tick Rs -185, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -667

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.