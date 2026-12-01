# Paper trading report

Updated 2026-12-01 14:46 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,753 | +13.88% | 0 | - | 236 |
| benchmark | 226,721 | +13.36% | 0 | - | 237 |
| intramonth | 214,815 | +7.41% | 0 | - | 235 |
| oracle | 212,915 | +6.46% | 0 | - | 233 |
| random_hold | 212,269 | +6.13% | 15 | 73% | 1,219 |
| intraweek | 209,493 | +4.75% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,630 | +3.81% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,013 | +3.51% | 3 | 67% | 385 |
| benchmark_smallcap | 204,876 | +2.44% | 0 | - | 237 |
| nifty_calls | 204,287 | +2.14% | 3 | 33% | 231 |
| snake_abs | 200,656 | +0.33% | 1 | 100% | 255 |
| snake_abs_conv | 200,455 | +0.23% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,685 | -0.16% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,976 | -2.51% | 16 | 44% | 2,768 |
| snake_anaconda | 192,399 | -3.80% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,756 | -15.62% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,474 (-4.76%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,054 | +2.07% |
| snake_viper_tick | +3,983 | +2.09% |
| snake_abs_exit | +3,631 | +1.78% |
| snake_abs_exit_conv | +1,830 | +0.89% |
| snake_abs | +1,808 | +0.91% |
| snake_abs_conv | +1,793 | +0.90% |
| intraweek | +1,750 | +0.84% |
| benchmark_smallcap | +1,738 | +0.85% |
| random_hold | +1,730 | +0.82% |
| unified | +1,587 | +0.70% |
| intramonth | +1,415 | +0.66% |
| snake_anaconda | +988 | +0.52% |
| gold | +362 | +0.21% |
| oracle | +318 | +0.15% |
| benchmark | +191 | +0.08% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | -3,229 | -1.56% |

Average per day so far: unified Rs +631, benchmark Rs +607, intramonth Rs +337, oracle Rs +294, random_hold Rs +279, intraweek Rs +216, snake_abs_exit Rs +186, snake_abs_exit_conv Rs +171, benchmark_smallcap Rs +122, nifty_calls Rs +97, snake_abs Rs +16, snake_abs_conv Rs +11, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -9, snake_viper_tick Rs -152, snake_anaconda Rs -195, snake_nonews Rs -264, snake Rs -282, gold Rs -710

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.