# Paper trading report

Updated 2026-12-07 11:43 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,168 | +14.08% | 0 | - | 236 |
| benchmark | 224,969 | +12.48% | 0 | - | 237 |
| intramonth | 216,495 | +8.25% | 0 | - | 235 |
| oracle | 216,255 | +8.13% | 0 | - | 233 |
| random_hold | 213,103 | +6.55% | 15 | 73% | 1,219 |
| snake_abs_exit | 209,871 | +4.94% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,684 | +3.84% | 3 | 67% | 414 |
| intraweek | 207,522 | +3.76% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,001 | +2.00% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,844 | -0.58% | 1 | 100% | 255 |
| snake_abs_conv | 198,662 | -0.67% | 1 | 100% | 255 |
| snake_viper_wild | 195,739 | -2.13% | 19 | 42% | 3,269 |
| snake_anaconda | 191,934 | -4.03% | 3 | 33% | 374 |
| snake_viper_tick | 191,236 | -4.38% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,293 | -13.35% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,811 (-4.59%).

Profit on 2026-12-07:

| Strategy | Rs | % |
|:---|---:|---:|
| gold | +4,669 | +2.77% |
| oracle | +3,000 | +1.41% |
| random_hold | +2,136 | +1.01% |
| unified | +1,000 | +0.44% |
| intramonth | +407 | +0.19% |
| benchmark_smallcap | +213 | +0.10% |
| benchmark | +46 | +0.02% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraweek | -160 | -0.08% |
| snake_anaconda | -1,702 | -0.88% |
| snake_viper_tick | -2,413 | -1.25% |
| snake_viper_wild | -2,499 | -1.26% |
| snake_abs_conv | -2,743 | -1.36% |
| snake_abs | -2,748 | -1.36% |
| snake_abs_exit_conv | -2,937 | -1.39% |
| snake_abs_exit | -2,942 | -1.38% |

Average per day so far: unified Rs +587, benchmark Rs +520, intramonth Rs +344, oracle Rs +339, random_hold Rs +273, snake_abs_exit Rs +219, snake_abs_exit_conv Rs +171, intraweek Rs +157, benchmark_smallcap Rs +91, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -25, snake_abs_conv Rs -30, snake_viper_wild Rs -107, snake_anaconda Rs -188, nifty_calls Rs -220, snake_viper_tick Rs -237, snake_nonews Rs -241, snake Rs -258, gold Rs -556

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.