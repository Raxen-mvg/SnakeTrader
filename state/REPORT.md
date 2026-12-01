# Paper trading report

Updated 2026-12-01 09:49 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,737 | +13.37% | 0 | - | 236 |
| benchmark | 226,706 | +13.35% | 0 | - | 237 |
| intramonth | 213,927 | +6.96% | 0 | - | 235 |
| oracle | 212,843 | +6.42% | 0 | - | 233 |
| random_hold | 211,198 | +5.60% | 15 | 73% | 1,219 |
| intraweek | 208,181 | +4.09% | 45 | 51% | 4,937 |
| nifty_calls | 206,457 | +3.23% | 3 | 33% | 231 |
| snake_abs_exit_conv | 206,377 | +3.19% | 3 | 67% | 385 |
| snake_abs_exit | 205,956 | +2.98% | 2 | 50% | 345 |
| benchmark_smallcap | 204,719 | +2.36% | 0 | - | 237 |
| snake_abs | 200,046 | +0.02% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs_conv | 199,858 | -0.07% | 1 | 100% | 255 |
| snake_viper_wild | 199,013 | -0.49% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,332 | -2.83% | 16 | 44% | 2,768 |
| snake_anaconda | 192,600 | -3.70% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 166,635 | -16.68% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,064 (-4.97%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,383 | +1.73% |
| snake_viper_tick | +3,340 | +1.75% |
| snake_abs_exit | +1,958 | +0.96% |
| benchmark_smallcap | +1,581 | +0.78% |
| snake_abs | +1,198 | +0.60% |
| snake_abs_conv | +1,195 | +0.60% |
| snake_abs_exit_conv | +1,194 | +0.58% |
| snake_anaconda | +1,190 | +0.62% |
| random_hold | +659 | +0.31% |
| unified | +571 | +0.25% |
| intramonth | +527 | +0.25% |
| intraweek | +438 | +0.21% |
| oracle | +246 | +0.12% |
| benchmark | +176 | +0.08% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | -1,059 | -0.51% |
| gold | -1,759 | -1.04% |

Average per day so far: unified Rs +608, benchmark Rs +607, intramonth Rs +317, oracle Rs +292, random_hold Rs +255, intraweek Rs +186, snake_abs_exit_conv Rs +156, nifty_calls Rs +147, snake_abs_exit Rs +145, benchmark_smallcap Rs +118, snake_abs Rs +1, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs_conv Rs -3, snake_viper_wild Rs -27, snake_viper_tick Rs -172, snake_anaconda Rs -190, snake_nonews Rs -264, snake Rs -282, gold Rs -758

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.