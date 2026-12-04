# Paper trading report

Updated 2026-12-04 14:52 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,955 | +13.48% | 0 | - | 236 |
| benchmark | 224,839 | +12.42% | 0 | - | 237 |
| intramonth | 215,776 | +7.89% | 0 | - | 235 |
| oracle | 212,968 | +6.48% | 0 | - | 233 |
| snake_abs_exit | 212,809 | +6.40% | 2 | 50% | 345 |
| random_hold | 210,960 | +5.48% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 210,121 | +5.06% | 3 | 67% | 414 |
| intraweek | 207,312 | +3.66% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,407 | +1.70% | 0 | - | 237 |
| snake_abs | 201,521 | +0.76% | 1 | 100% | 255 |
| snake_abs_conv | 201,332 | +0.67% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,120 | -1.44% | 19 | 42% | 3,269 |
| snake_anaconda | 193,521 | -3.24% | 3 | 33% | 374 |
| snake_viper_tick | 192,543 | -3.73% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,624 | -15.69% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,396 (-5.30%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,493 | +2.16% |
| snake_abs_exit_conv | +2,685 | +1.29% |
| snake_anaconda | +1,634 | +0.85% |
| snake_abs_conv | +1,361 | +0.68% |
| snake_abs | +1,346 | +0.67% |
| oracle | +978 | +0.46% |
| benchmark | +880 | +0.39% |
| unified | +114 | +0.05% |
| random_hold | +9 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intramonth | -251 | -0.12% |
| intraweek | -491 | -0.24% |
| benchmark_smallcap | -897 | -0.44% |
| gold | -1,759 | -1.03% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -4,987 | -2.52% |
| snake_viper_wild | -5,148 | -2.54% |

Average per day so far: unified Rs +574, benchmark Rs +528, intramonth Rs +336, snake_abs_exit Rs +291, oracle Rs +276, random_hold Rs +233, snake_abs_exit_conv Rs +230, intraweek Rs +156, benchmark_smallcap Rs +79, snake_abs Rs +34, snake_abs_conv Rs +30, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -74, snake_anaconda Rs -154, snake_viper_tick Rs -207, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -668

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.