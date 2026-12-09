# Paper trading report

Updated 2026-12-09 13:52 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,422 | +14.21% | 0 | - | 236 |
| benchmark | 225,964 | +12.98% | 0 | - | 237 |
| intramonth | 217,247 | +8.62% | 0 | - | 235 |
| oracle | 215,971 | +7.99% | 1 | 0% | 279 |
| random_hold | 212,865 | +6.43% | 15 | 73% | 1,219 |
| snake_abs_exit | 209,256 | +4.63% | 2 | 50% | 345 |
| intraweek | 208,266 | +4.13% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 205,915 | +2.96% | 3 | 67% | 414 |
| benchmark_smallcap | 205,661 | +2.83% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 196,851 | -1.57% | 1 | 100% | 255 |
| snake_abs_conv | 196,658 | -1.67% | 1 | 100% | 255 |
| snake_viper_wild | 195,294 | -2.35% | 19 | 42% | 3,269 |
| snake_viper_tick | 190,750 | -4.62% | 18 | 39% | 3,056 |
| snake_anaconda | 189,846 | -5.08% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,964 | -13.52% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,097 (-4.45%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,130 | +0.55% |
| benchmark_smallcap | +773 | +0.38% |
| random_hold | +303 | +0.14% |
| gold_trend | +0 | +0.00% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| intramonth | -289 | -0.13% |
| unified | -378 | -0.17% |
| gold | -723 | -0.42% |
| benchmark | -757 | -0.33% |
| snake_viper_tick | -928 | -0.48% |
| snake_viper_wild | -966 | -0.49% |
| oracle | -1,523 | -0.70% |
| snake_abs | -1,708 | -0.86% |
| snake_abs_conv | -1,711 | -0.86% |
| snake_abs_exit_conv | -1,737 | -0.84% |
| snake_abs_exit | -1,774 | -0.84% |
| snake_anaconda | -2,437 | -1.27% |

Average per day so far: unified Rs +568, benchmark Rs +519, intramonth Rs +345, oracle Rs +319, random_hold Rs +257, snake_abs_exit Rs +197, intraweek Rs +165, snake_abs_exit_conv Rs +126, benchmark_smallcap Rs +123, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -66, snake_abs_conv Rs -71, snake_viper_wild Rs -112, nifty_calls Rs -211, snake_anaconda Rs -226, snake_nonews Rs -231, snake_viper_tick Rs -237, snake Rs -248, gold Rs -541

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.