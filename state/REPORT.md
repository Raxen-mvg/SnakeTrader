# Paper trading report

Updated 2026-12-11 13:52 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,079 | +13.04% | 0 | - | 237 |
| unified | 222,812 | +11.41% | 0 | - | 236 |
| oracle | 216,098 | +8.05% | 1 | 0% | 279 |
| intramonth | 213,511 | +6.75% | 0 | - | 235 |
| random_hold | 212,625 | +6.31% | 16 | 69% | 1,247 |
| snake_abs_exit | 210,971 | +5.49% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,906 | +3.95% | 3 | 67% | 414 |
| intraweek | 207,809 | +3.90% | 50 | 52% | 5,474 |
| benchmark_smallcap | 203,878 | +1.94% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,392 | -0.30% | 1 | 100% | 255 |
| snake_abs_conv | 199,215 | -0.39% | 1 | 100% | 255 |
| snake_viper_wild | 192,702 | -3.65% | 19 | 42% | 3,269 |
| snake_anaconda | 192,607 | -3.70% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake_viper_tick | 188,251 | -5.88% | 18 | 39% | 3,056 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 170,614 | -14.69% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,926 (-5.54%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,661 | +1.94% |
| snake_viper_tick | +3,553 | +1.92% |
| intraweek | +1,076 | +0.52% |
| benchmark | +1,071 | +0.48% |
| random_hold | +73 | +0.03% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_abs_exit_conv | -217 | -0.10% |
| snake_abs_exit | -346 | -0.16% |
| benchmark_smallcap | -751 | -0.37% |
| oracle | -899 | -0.41% |
| snake_abs | -1,048 | -0.52% |
| snake_abs_conv | -1,067 | -0.53% |
| snake_anaconda | -1,128 | -0.58% |
| gold | -2,762 | -1.59% |
| intramonth | -3,003 | -1.39% |
| unified | -3,136 | -1.39% |

Average per day so far: benchmark Rs +502, unified Rs +439, oracle Rs +310, intramonth Rs +260, random_hold Rs +243, snake_abs_exit Rs +224, snake_abs_exit_conv Rs +161, intraweek Rs +150, benchmark_smallcap Rs +81, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -12, snake_abs_conv Rs -16, snake_anaconda Rs -157, snake_viper_wild Rs -166, nifty_calls Rs -203, snake_nonews Rs -222, snake Rs -238, snake_viper_tick Rs -287, gold Rs -565

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.