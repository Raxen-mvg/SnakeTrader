# Paper trading report

Updated 2026-12-04 13:01 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,118 | +13.56% | 0 | - | 236 |
| benchmark | 224,434 | +12.22% | 0 | - | 237 |
| intramonth | 215,761 | +7.88% | 0 | - | 235 |
| snake_abs_exit | 212,978 | +6.49% | 2 | 50% | 345 |
| oracle | 212,691 | +6.35% | 0 | - | 233 |
| random_hold | 211,945 | +5.97% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 210,192 | +5.10% | 3 | 67% | 414 |
| intraweek | 208,226 | +4.11% | 45 | 51% | 4,937 |
| benchmark_smallcap | 202,746 | +1.37% | 0 | - | 237 |
| snake_abs | 201,376 | +0.69% | 1 | 100% | 255 |
| snake_abs_conv | 201,193 | +0.60% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 196,927 | -1.54% | 19 | 42% | 3,269 |
| snake_anaconda | 193,638 | -3.18% | 3 | 33% | 374 |
| snake_viper_tick | 192,345 | -3.83% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,822 | -15.59% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,451 (-5.27%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,662 | +2.24% |
| snake_abs_exit_conv | +2,756 | +1.33% |
| snake_anaconda | +1,751 | +0.91% |
| snake_abs_conv | +1,222 | +0.61% |
| snake_abs | +1,201 | +0.60% |
| random_hold | +993 | +0.47% |
| oracle | +701 | +0.33% |
| benchmark | +474 | +0.21% |
| intraweek | +423 | +0.20% |
| unified | +277 | +0.12% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intramonth | -266 | -0.12% |
| benchmark_smallcap | -1,558 | -0.76% |
| gold | -1,562 | -0.92% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -5,185 | -2.62% |
| snake_viper_wild | -5,341 | -2.64% |

Average per day so far: unified Rs +577, benchmark Rs +520, intramonth Rs +335, snake_abs_exit Rs +295, oracle Rs +270, random_hold Rs +254, snake_abs_exit_conv Rs +232, intraweek Rs +175, benchmark_smallcap Rs +64, snake_abs Rs +31, snake_abs_conv Rs +27, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -79, snake_anaconda Rs -151, snake_viper_tick Rs -213, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -663

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.