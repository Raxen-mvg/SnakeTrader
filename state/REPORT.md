# Paper trading report

Updated 2026-12-04 12:28 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,407 | +13.20% | 0 | - | 236 |
| benchmark | 224,418 | +12.21% | 0 | - | 237 |
| intramonth | 215,218 | +7.61% | 0 | - | 235 |
| oracle | 212,302 | +6.15% | 0 | - | 233 |
| snake_abs_exit | 212,204 | +6.10% | 2 | 50% | 345 |
| random_hold | 211,620 | +5.81% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 209,303 | +4.65% | 3 | 67% | 414 |
| intraweek | 207,743 | +3.87% | 45 | 51% | 4,937 |
| benchmark_smallcap | 202,667 | +1.33% | 0 | - | 237 |
| snake_abs | 200,371 | +0.18% | 1 | 100% | 255 |
| snake_abs_conv | 200,182 | +0.09% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,728 | -1.14% | 19 | 42% | 3,269 |
| snake_viper_tick | 193,114 | -3.44% | 18 | 39% | 3,056 |
| snake_anaconda | 192,677 | -3.66% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,150 | -15.43% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,052 (-5.47%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +3,889 | +1.87% |
| snake_abs_exit_conv | +1,867 | +0.90% |
| snake_anaconda | +790 | +0.41% |
| random_hold | +668 | +0.32% |
| benchmark | +459 | +0.20% |
| oracle | +312 | +0.15% |
| snake_abs_conv | +211 | +0.11% |
| snake_abs | +196 | +0.10% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| intraweek | -59 | -0.03% |
| unified | -434 | -0.19% |
| intramonth | -809 | -0.38% |
| gold | -1,233 | -0.72% |
| benchmark_smallcap | -1,637 | -0.80% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -4,416 | -2.23% |
| snake_viper_wild | -4,540 | -2.25% |

Average per day so far: unified Rs +562, benchmark Rs +520, intramonth Rs +324, snake_abs_exit Rs +277, oracle Rs +262, random_hold Rs +247, snake_abs_exit_conv Rs +211, intraweek Rs +165, benchmark_smallcap Rs +62, snake_abs Rs +8, snake_abs_conv Rs +4, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -58, snake_anaconda Rs -174, snake_viper_tick Rs -191, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -656

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.