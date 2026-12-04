# Paper trading report

Updated 2026-12-04 11:49 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,110 | +13.05% | 0 | - | 236 |
| benchmark | 224,510 | +12.26% | 0 | - | 237 |
| intramonth | 215,149 | +7.57% | 0 | - | 235 |
| snake_abs_exit | 212,652 | +6.33% | 2 | 50% | 345 |
| oracle | 212,320 | +6.16% | 0 | - | 233 |
| random_hold | 211,639 | +5.82% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 209,748 | +4.87% | 3 | 67% | 414 |
| intraweek | 207,777 | +3.89% | 45 | 51% | 4,937 |
| benchmark_smallcap | 202,679 | +1.34% | 0 | - | 237 |
| snake_abs | 200,402 | +0.20% | 1 | 100% | 255 |
| snake_abs_conv | 200,213 | +0.11% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,902 | -0.55% | 19 | 42% | 3,269 |
| snake_viper_tick | 194,250 | -2.88% | 18 | 39% | 3,056 |
| snake_anaconda | 192,665 | -3.67% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,871 | -15.56% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,013 (-5.49%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,336 | +2.08% |
| snake_abs_exit_conv | +2,312 | +1.11% |
| snake_anaconda | +777 | +0.41% |
| random_hold | +688 | +0.33% |
| benchmark | +551 | +0.25% |
| oracle | +329 | +0.15% |
| snake_abs_conv | +242 | +0.12% |
| snake_abs | +227 | +0.11% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| intraweek | -25 | -0.01% |
| unified | -731 | -0.32% |
| intramonth | -878 | -0.41% |
| gold | -1,512 | -0.89% |
| benchmark_smallcap | -1,625 | -0.80% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -3,280 | -1.66% |
| snake_viper_wild | -3,366 | -1.66% |

Average per day so far: unified Rs +556, benchmark Rs +521, intramonth Rs +322, snake_abs_exit Rs +288, oracle Rs +262, random_hold Rs +248, snake_abs_exit_conv Rs +222, intraweek Rs +165, benchmark_smallcap Rs +62, snake_abs Rs +9, snake_abs_conv Rs +5, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -28, snake_viper_tick Rs -160, snake_anaconda Rs -175, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -662

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.