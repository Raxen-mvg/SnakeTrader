# Paper trading report

Updated 2026-12-09 12:19 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,465 | +14.23% | 0 | - | 236 |
| benchmark | 226,385 | +13.19% | 0 | - | 237 |
| intramonth | 217,251 | +8.63% | 0 | - | 235 |
| oracle | 216,143 | +8.07% | 1 | 0% | 279 |
| random_hold | 213,124 | +6.56% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,302 | +5.65% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,086 | +4.04% | 3 | 67% | 414 |
| intraweek | 207,767 | +3.88% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,773 | +2.89% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,590 | -0.70% | 1 | 100% | 255 |
| snake_abs_conv | 198,395 | -0.80% | 1 | 100% | 255 |
| snake_viper_wild | 196,604 | -1.70% | 19 | 42% | 3,269 |
| snake_viper_tick | 192,023 | -3.99% | 18 | 39% | 3,056 |
| snake_anaconda | 191,562 | -4.22% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,521 | -13.74% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,253 (-4.37%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark_smallcap | +886 | +0.43% |
| intraweek | +630 | +0.30% |
| random_hold | +562 | +0.26% |
| snake_abs_exit_conv | +434 | +0.21% |
| snake_viper_tick | +345 | +0.18% |
| snake_viper_wild | +344 | +0.17% |
| snake_abs_exit | +272 | +0.13% |
| snake_abs | +30 | +0.01% |
| snake_abs_conv | +26 | +0.01% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| intramonth | -285 | -0.13% |
| unified | -335 | -0.15% |
| benchmark | -337 | -0.15% |
| snake_anaconda | -721 | -0.38% |
| gold | -1,167 | -0.67% |
| oracle | -1,350 | -0.62% |

Average per day so far: unified Rs +569, benchmark Rs +528, intramonth Rs +345, oracle Rs +323, random_hold Rs +262, snake_abs_exit Rs +240, snake_abs_exit_conv Rs +172, intraweek Rs +155, benchmark_smallcap Rs +125, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -29, snake_abs_conv Rs -34, snake_viper_wild Rs -81, snake_anaconda Rs -188, snake_viper_tick Rs -205, nifty_calls Rs -211, snake_nonews Rs -231, snake Rs -248, gold Rs -550

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.