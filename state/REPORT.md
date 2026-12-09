# Paper trading report

Updated 2026-12-09 12:16 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,439 | +14.22% | 0 | - | 236 |
| benchmark | 226,423 | +13.21% | 0 | - | 237 |
| intramonth | 217,269 | +8.63% | 0 | - | 235 |
| oracle | 216,218 | +8.11% | 1 | 0% | 279 |
| random_hold | 213,145 | +6.57% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,308 | +5.65% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,077 | +4.04% | 3 | 67% | 414 |
| intraweek | 207,811 | +3.91% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,761 | +2.88% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,569 | -0.72% | 1 | 100% | 255 |
| snake_abs_conv | 198,374 | -0.81% | 1 | 100% | 255 |
| snake_viper_wild | 196,692 | -1.65% | 19 | 42% | 3,269 |
| snake_viper_tick | 192,107 | -3.95% | 18 | 39% | 3,056 |
| snake_anaconda | 191,567 | -4.22% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,685 | -13.66% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,266 (-4.37%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark_smallcap | +874 | +0.43% |
| intraweek | +675 | +0.33% |
| random_hold | +583 | +0.27% |
| snake_viper_wild | +432 | +0.22% |
| snake_viper_tick | +429 | +0.22% |
| snake_abs_exit_conv | +425 | +0.20% |
| snake_abs_exit | +279 | +0.13% |
| snake_abs | +9 | +0.00% |
| snake_abs_conv | +6 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| intramonth | -268 | -0.12% |
| benchmark | -298 | -0.13% |
| unified | -361 | -0.16% |
| snake_anaconda | -716 | -0.37% |
| gold | -1,003 | -0.58% |
| oracle | -1,276 | -0.59% |

Average per day so far: unified Rs +569, benchmark Rs +528, intramonth Rs +345, oracle Rs +324, random_hold Rs +263, snake_abs_exit Rs +241, snake_abs_exit_conv Rs +172, intraweek Rs +156, benchmark_smallcap Rs +125, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -30, snake_abs_conv Rs -35, snake_viper_wild Rs -79, snake_anaconda Rs -187, snake_viper_tick Rs -202, nifty_calls Rs -211, snake_nonews Rs -231, snake Rs -248, gold Rs -546

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.