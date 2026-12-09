# Paper trading report

Updated 2026-12-09 13:49 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,417 | +14.21% | 0 | - | 236 |
| benchmark | 225,926 | +12.96% | 0 | - | 237 |
| intramonth | 217,232 | +8.62% | 0 | - | 235 |
| oracle | 215,902 | +7.95% | 1 | 0% | 279 |
| random_hold | 212,883 | +6.44% | 15 | 73% | 1,219 |
| snake_abs_exit | 209,121 | +4.56% | 2 | 50% | 345 |
| intraweek | 208,247 | +4.12% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 206,061 | +3.03% | 3 | 67% | 414 |
| benchmark_smallcap | 205,661 | +2.83% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 196,695 | -1.65% | 1 | 100% | 255 |
| snake_abs_conv | 196,500 | -1.75% | 1 | 100% | 255 |
| snake_viper_wild | 196,252 | -1.87% | 19 | 42% | 3,269 |
| snake_viper_tick | 191,691 | -4.15% | 18 | 39% | 3,056 |
| snake_anaconda | 189,697 | -5.15% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,915 | -13.54% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,087 (-4.46%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,110 | +0.54% |
| benchmark_smallcap | +773 | +0.38% |
| random_hold | +321 | +0.15% |
| snake_viper_tick | +13 | +0.01% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake_viper_wild | -7 | -0.00% |
| intramonth | -304 | -0.14% |
| unified | -383 | -0.17% |
| gold | -773 | -0.45% |
| benchmark | -796 | -0.35% |
| snake_abs_exit_conv | -1,591 | -0.77% |
| oracle | -1,592 | -0.73% |
| snake_abs | -1,865 | -0.94% |
| snake_abs_conv | -1,869 | -0.94% |
| snake_abs_exit | -1,909 | -0.91% |
| snake_anaconda | -2,586 | -1.34% |

Average per day so far: unified Rs +568, benchmark Rs +519, intramonth Rs +345, oracle Rs +318, random_hold Rs +258, snake_abs_exit Rs +194, intraweek Rs +165, snake_abs_exit_conv Rs +129, benchmark_smallcap Rs +123, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -69, snake_abs_conv Rs -74, snake_viper_wild Rs -89, nifty_calls Rs -211, snake_viper_tick Rs -213, snake_anaconda Rs -229, snake_nonews Rs -231, snake Rs -248, gold Rs -542

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.