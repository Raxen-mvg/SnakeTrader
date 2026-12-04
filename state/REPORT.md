# Paper trading report

Updated 2026-12-04 14:34 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,950 | +13.47% | 0 | - | 236 |
| benchmark | 224,510 | +12.26% | 0 | - | 237 |
| intramonth | 215,635 | +7.82% | 0 | - | 235 |
| snake_abs_exit | 212,635 | +6.32% | 2 | 50% | 345 |
| oracle | 212,624 | +6.31% | 0 | - | 233 |
| random_hold | 211,014 | +5.51% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 210,278 | +5.14% | 3 | 67% | 414 |
| intraweek | 207,158 | +3.58% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,228 | +1.61% | 0 | - | 237 |
| snake_abs | 201,410 | +0.70% | 1 | 100% | 255 |
| snake_abs_conv | 201,219 | +0.61% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,918 | -1.04% | 19 | 42% | 3,269 |
| snake_viper_tick | 193,330 | -3.33% | 18 | 39% | 3,056 |
| snake_anaconda | 193,244 | -3.38% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,854 | -15.57% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,291 (-5.35%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,319 | +2.07% |
| snake_abs_exit_conv | +2,842 | +1.37% |
| snake_anaconda | +1,357 | +0.71% |
| snake_abs_conv | +1,248 | +0.62% |
| snake_abs | +1,235 | +0.62% |
| oracle | +634 | +0.30% |
| benchmark | +551 | +0.25% |
| unified | +109 | +0.05% |
| random_hold | +63 | +0.03% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intramonth | -392 | -0.18% |
| intraweek | -645 | -0.31% |
| benchmark_smallcap | -1,076 | -0.53% |
| gold | -1,529 | -0.90% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -4,200 | -2.13% |
| snake_viper_wild | -4,350 | -2.15% |

Average per day so far: unified Rs +573, benchmark Rs +521, intramonth Rs +333, snake_abs_exit Rs +287, oracle Rs +269, random_hold Rs +234, snake_abs_exit_conv Rs +234, intraweek Rs +152, benchmark_smallcap Rs +75, snake_abs Rs +31, snake_abs_conv Rs +28, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -53, snake_anaconda Rs -161, snake_viper_tick Rs -185, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -663

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.