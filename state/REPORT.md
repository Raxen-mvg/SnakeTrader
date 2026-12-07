# Paper trading report

Updated 2026-12-07 12:01 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,312 | +14.16% | 0 | - | 236 |
| benchmark | 224,939 | +12.47% | 0 | - | 237 |
| intramonth | 216,688 | +8.34% | 0 | - | 235 |
| oracle | 216,354 | +8.18% | 0 | - | 233 |
| random_hold | 212,618 | +6.31% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,025 | +5.01% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,001 | +4.00% | 3 | 67% | 414 |
| intraweek | 207,151 | +3.58% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,136 | +2.07% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,990 | -0.51% | 1 | 100% | 255 |
| snake_abs_conv | 198,809 | -0.60% | 1 | 100% | 255 |
| snake_viper_wild | 196,180 | -1.91% | 19 | 42% | 3,269 |
| snake_anaconda | 192,086 | -3.96% | 3 | 33% | 374 |
| snake_viper_tick | 191,671 | -4.17% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,392 | -13.30% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,846 (-4.58%).

Profit on 2026-12-07:

| Strategy | Rs | % |
|:---|---:|---:|
| gold | +4,768 | +2.83% |
| oracle | +3,099 | +1.45% |
| random_hold | +1,651 | +0.78% |
| unified | +1,145 | +0.50% |
| intramonth | +600 | +0.28% |
| benchmark_smallcap | +348 | +0.17% |
| benchmark | +15 | +0.01% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraweek | -531 | -0.26% |
| snake_anaconda | -1,550 | -0.80% |
| snake_viper_tick | -1,979 | -1.02% |
| snake_viper_wild | -2,057 | -1.04% |
| snake_abs_conv | -2,596 | -1.29% |
| snake_abs | -2,602 | -1.29% |
| snake_abs_exit_conv | -2,619 | -1.24% |
| snake_abs_exit | -2,788 | -1.31% |

Average per day so far: unified Rs +590, benchmark Rs +520, intramonth Rs +348, oracle Rs +341, random_hold Rs +263, snake_abs_exit Rs +223, snake_abs_exit_conv Rs +178, intraweek Rs +149, benchmark_smallcap Rs +94, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -22, snake_abs_conv Rs -26, snake_viper_wild Rs -95, snake_anaconda Rs -184, nifty_calls Rs -220, snake_viper_tick Rs -225, snake_nonews Rs -241, snake Rs -258, gold Rs -554

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.