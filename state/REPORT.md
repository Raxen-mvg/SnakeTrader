# Paper trading report

Updated 2026-12-04 12:10 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,403 | +13.20% | 0 | - | 236 |
| benchmark | 224,357 | +12.18% | 0 | - | 237 |
| intramonth | 215,579 | +7.79% | 0 | - | 235 |
| oracle | 212,466 | +6.23% | 0 | - | 233 |
| snake_abs_exit | 212,365 | +6.18% | 2 | 50% | 345 |
| random_hold | 211,854 | +5.93% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 209,435 | +4.72% | 3 | 67% | 414 |
| intraweek | 208,140 | +4.07% | 45 | 51% | 4,937 |
| benchmark_smallcap | 202,690 | +1.34% | 0 | - | 237 |
| snake_abs | 200,544 | +0.27% | 1 | 100% | 255 |
| snake_abs_conv | 200,354 | +0.18% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,623 | -1.19% | 19 | 42% | 3,269 |
| snake_viper_tick | 193,012 | -3.49% | 18 | 39% | 3,056 |
| snake_anaconda | 192,803 | -3.60% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,315 | -15.34% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,193 (-5.40%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,049 | +1.94% |
| snake_abs_exit_conv | +1,999 | +0.96% |
| snake_anaconda | +915 | +0.48% |
| random_hold | +902 | +0.43% |
| oracle | +476 | +0.22% |
| benchmark | +398 | +0.18% |
| snake_abs_conv | +383 | +0.19% |
| snake_abs | +369 | +0.18% |
| intraweek | +337 | +0.16% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| unified | -438 | -0.19% |
| intramonth | -447 | -0.21% |
| gold | -1,069 | -0.63% |
| benchmark_smallcap | -1,614 | -0.79% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -4,517 | -2.29% |
| snake_viper_wild | -4,645 | -2.30% |

Average per day so far: unified Rs +562, benchmark Rs +518, intramonth Rs +331, snake_abs_exit Rs +281, oracle Rs +265, random_hold Rs +252, snake_abs_exit_conv Rs +214, intraweek Rs +173, benchmark_smallcap Rs +63, snake_abs Rs +12, snake_abs_conv Rs +8, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -61, snake_anaconda Rs -171, snake_viper_tick Rs -194, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -653

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.