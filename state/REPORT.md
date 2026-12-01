# Paper trading report

Updated 2026-12-01 11:22 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,197 | +13.10% | 0 | - | 236 |
| benchmark | 225,933 | +12.97% | 0 | - | 237 |
| intramonth | 213,168 | +6.58% | 0 | - | 235 |
| oracle | 212,738 | +6.37% | 0 | - | 233 |
| random_hold | 210,974 | +5.49% | 15 | 73% | 1,219 |
| intraweek | 208,035 | +4.02% | 45 | 51% | 4,937 |
| snake_abs_exit | 206,923 | +3.46% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,701 | +3.35% | 3 | 67% | 385 |
| benchmark_smallcap | 204,450 | +2.23% | 0 | - | 237 |
| nifty_calls | 201,321 | +0.66% | 3 | 33% | 231 |
| snake_abs | 200,351 | +0.18% | 1 | 100% | 255 |
| snake_abs_conv | 200,155 | +0.08% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,632 | -0.18% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,929 | -2.54% | 16 | 44% | 2,768 |
| snake_anaconda | 192,282 | -3.86% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 166,980 | -16.51% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,366 (-5.32%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,002 | +2.05% |
| snake_viper_tick | +3,936 | +2.06% |
| snake_abs_exit | +2,924 | +1.43% |
| snake_abs_exit_conv | +1,518 | +0.74% |
| snake_abs | +1,504 | +0.76% |
| snake_abs_conv | +1,493 | +0.75% |
| benchmark_smallcap | +1,312 | +0.65% |
| snake_anaconda | +872 | +0.46% |
| random_hold | +435 | +0.21% |
| intraweek | +292 | +0.14% |
| oracle | +141 | +0.07% |
| unified | +31 | +0.01% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intramonth | -232 | -0.11% |
| benchmark | -597 | -0.26% |
| gold | -1,414 | -0.84% |
| nifty_calls | -6,195 | -2.98% |

Average per day so far: unified Rs +595, benchmark Rs +589, intramonth Rs +299, oracle Rs +289, random_hold Rs +249, intraweek Rs +183, snake_abs_exit Rs +169, snake_abs_exit_conv Rs +163, benchmark_smallcap Rs +111, nifty_calls Rs +30, snake_abs Rs +8, snake_abs_conv Rs +4, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -10, snake_viper_tick Rs -154, snake_anaconda Rs -198, snake_nonews Rs -264, snake Rs -282, gold Rs -750

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.