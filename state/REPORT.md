# Paper trading report

Updated 2026-11-30 11:20 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,287 | +13.14% | 0 | - | 236 |
| benchmark | 225,505 | +12.75% | 0 | - | 237 |
| intramonth | 213,531 | +6.76% | 0 | - | 235 |
| oracle | 213,438 | +6.72% | 0 | - | 233 |
| random_hold | 210,810 | +5.41% | 14 | 71% | 1,093 |
| intraweek | 207,159 | +3.58% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 206,429 | +3.21% | 2 | 50% | 345 |
| snake_abs_exit | 205,816 | +2.91% | 2 | 50% | 345 |
| benchmark_smallcap | 203,262 | +1.63% | 0 | - | 237 |
| nifty_calls | 202,807 | +1.40% | 3 | 33% | 231 |
| snake_abs | 200,331 | +0.17% | 1 | 100% | 255 |
| snake_abs_conv | 200,158 | +0.08% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,813 | -1.09% | 17 | 47% | 2,973 |
| snake_anaconda | 193,463 | -3.27% | 3 | 33% | 374 |
| snake_viper_tick | 193,113 | -3.44% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,233 | -15.38% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,060 (-4.97%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,958 | +2.57% |
| snake_viper_tick | +3,535 | +1.86% |
| unified | +2,822 | +1.26% |
| intramonth | +2,369 | +1.12% |
| benchmark | +2,066 | +0.92% |
| oracle | +1,838 | +0.87% |
| benchmark_smallcap | +1,816 | +0.90% |
| snake_abs_exit | +1,523 | +0.74% |
| nifty_calls | +971 | +0.48% |
| snake_abs_conv | +644 | +0.32% |
| snake_abs | +627 | +0.31% |
| snake_anaconda | +438 | +0.23% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_abs_exit_conv | -106 | -0.05% |
| random_hold | -556 | -0.26% |
| intraweek | -737 | -0.35% |
| gold | -1,397 | -0.82% |

Average per day so far: unified Rs +611, benchmark Rs +593, intramonth Rs +315, oracle Rs +313, random_hold Rs +251, intraweek Rs +166, snake_abs_exit_conv Rs +161, snake_abs_exit Rs +145, benchmark_smallcap Rs +84, nifty_calls Rs +65, snake_abs Rs +8, snake_abs_conv Rs +4, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -62, snake_anaconda Rs -172, snake_viper_tick Rs -215, snake_nonews Rs -270, snake Rs -289, gold Rs -716

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.