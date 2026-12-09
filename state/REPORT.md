# Paper trading report

Updated 2026-12-09 12:34 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,593 | +14.30% | 0 | - | 236 |
| benchmark | 226,553 | +13.28% | 0 | - | 237 |
| intramonth | 217,391 | +8.70% | 0 | - | 235 |
| oracle | 216,188 | +8.09% | 1 | 0% | 279 |
| random_hold | 213,079 | +6.54% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,327 | +5.66% | 2 | 50% | 345 |
| intraweek | 208,224 | +4.11% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,654 | +3.83% | 3 | 67% | 414 |
| benchmark_smallcap | 205,851 | +2.93% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,728 | -0.64% | 1 | 100% | 255 |
| snake_abs_conv | 198,537 | -0.73% | 1 | 100% | 255 |
| snake_viper_wild | 194,262 | -2.87% | 19 | 42% | 3,269 |
| snake_anaconda | 191,780 | -4.11% | 3 | 33% | 374 |
| snake_viper_tick | 189,734 | -5.13% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,340 | -13.83% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,304 (-4.35%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,088 | +0.53% |
| benchmark_smallcap | +964 | +0.47% |
| random_hold | +517 | +0.24% |
| snake_abs_exit | +297 | +0.14% |
| snake_abs_conv | +169 | +0.09% |
| snake_abs | +168 | +0.09% |
| snake_abs_exit_conv | +2 | +0.00% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| intramonth | -146 | -0.07% |
| benchmark | -168 | -0.07% |
| unified | -207 | -0.09% |
| snake_anaconda | -503 | -0.26% |
| oracle | -1,306 | -0.60% |
| gold | -1,348 | -0.78% |
| snake_viper_tick | -1,943 | -1.01% |
| snake_viper_wild | -1,997 | -1.02% |

Average per day so far: unified Rs +572, benchmark Rs +531, intramonth Rs +348, oracle Rs +324, random_hold Rs +262, snake_abs_exit Rs +241, intraweek Rs +164, snake_abs_exit_conv Rs +163, benchmark_smallcap Rs +127, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -27, snake_abs_conv Rs -31, snake_viper_wild Rs -137, snake_anaconda Rs -183, nifty_calls Rs -211, snake_nonews Rs -231, snake Rs -248, snake_viper_tick Rs -263, gold Rs -553

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.