# Paper trading report

Updated 2026-12-04 14:07 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,879 | +13.44% | 0 | - | 236 |
| benchmark | 225,008 | +12.50% | 0 | - | 237 |
| intramonth | 215,437 | +7.72% | 0 | - | 235 |
| snake_abs_exit | 212,998 | +6.50% | 2 | 50% | 345 |
| oracle | 212,595 | +6.30% | 0 | - | 233 |
| random_hold | 211,335 | +5.67% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 210,387 | +5.19% | 3 | 67% | 414 |
| intraweek | 207,309 | +3.65% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,273 | +1.64% | 0 | - | 237 |
| snake_abs | 201,843 | +0.92% | 1 | 100% | 255 |
| snake_abs_conv | 201,655 | +0.83% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 196,311 | -1.84% | 19 | 42% | 3,269 |
| snake_anaconda | 194,351 | -2.83% | 3 | 33% | 374 |
| snake_viper_tick | 191,762 | -4.12% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,052 | -15.47% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,307 (-5.35%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,683 | +2.25% |
| snake_abs_exit_conv | +2,951 | +1.42% |
| snake_anaconda | +2,463 | +1.28% |
| snake_abs_conv | +1,684 | +0.84% |
| snake_abs | +1,668 | +0.83% |
| benchmark | +1,048 | +0.47% |
| oracle | +605 | +0.28% |
| random_hold | +383 | +0.18% |
| unified | +37 | +0.02% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraweek | -494 | -0.24% |
| intramonth | -590 | -0.27% |
| benchmark_smallcap | -1,031 | -0.51% |
| gold | -1,332 | -0.78% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -5,768 | -2.92% |
| snake_viper_wild | -5,956 | -2.94% |

Average per day so far: unified Rs +572, benchmark Rs +532, intramonth Rs +328, snake_abs_exit Rs +295, oracle Rs +268, random_hold Rs +241, snake_abs_exit_conv Rs +236, intraweek Rs +156, benchmark_smallcap Rs +76, snake_abs Rs +41, snake_abs_conv Rs +38, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -95, snake_anaconda Rs -135, nifty_calls Rs -224, snake_viper_tick Rs -229, snake_nonews Rs -246, snake Rs -264, gold Rs -658

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.