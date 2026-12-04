# Paper trading report

Updated 2026-12-04 14:58 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,034 | +13.52% | 0 | - | 236 |
| benchmark | 224,847 | +12.42% | 0 | - | 237 |
| intramonth | 215,838 | +7.92% | 0 | - | 235 |
| snake_abs_exit | 212,954 | +6.48% | 2 | 50% | 345 |
| oracle | 212,744 | +6.37% | 0 | - | 233 |
| random_hold | 210,940 | +5.47% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 210,156 | +5.08% | 3 | 67% | 414 |
| intraweek | 207,409 | +3.70% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,620 | +1.81% | 0 | - | 237 |
| snake_abs | 201,421 | +0.71% | 1 | 100% | 255 |
| snake_abs_conv | 201,232 | +0.62% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,626 | -1.19% | 19 | 42% | 3,269 |
| snake_anaconda | 193,334 | -3.33% | 3 | 33% | 374 |
| snake_viper_tick | 193,027 | -3.49% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,690 | -15.65% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,421 (-5.29%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,638 | +2.23% |
| snake_abs_exit_conv | +2,720 | +1.31% |
| snake_anaconda | +1,446 | +0.75% |
| snake_abs_conv | +1,261 | +0.63% |
| snake_abs | +1,246 | +0.62% |
| benchmark | +887 | +0.40% |
| oracle | +754 | +0.36% |
| unified | +193 | +0.09% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| random_hold | -11 | -0.01% |
| intramonth | -188 | -0.09% |
| intraweek | -394 | -0.19% |
| benchmark_smallcap | -684 | -0.34% |
| gold | -1,693 | -0.99% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -4,502 | -2.28% |
| snake_viper_wild | -4,642 | -2.29% |

Average per day so far: unified Rs +575, benchmark Rs +529, intramonth Rs +337, snake_abs_exit Rs +294, oracle Rs +271, random_hold Rs +233, snake_abs_exit_conv Rs +231, intraweek Rs +158, benchmark_smallcap Rs +84, snake_abs Rs +32, snake_abs_conv Rs +28, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -61, snake_anaconda Rs -159, snake_viper_tick Rs -194, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -666

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.