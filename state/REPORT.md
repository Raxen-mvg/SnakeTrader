# Paper trading report

Updated 2026-12-07 11:28 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,412 | +14.21% | 0 | - | 236 |
| benchmark | 225,122 | +12.56% | 0 | - | 237 |
| intramonth | 216,762 | +8.38% | 0 | - | 235 |
| oracle | 216,360 | +8.18% | 0 | - | 233 |
| random_hold | 213,344 | +6.67% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,241 | +5.12% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,459 | +4.23% | 3 | 67% | 414 |
| intraweek | 207,546 | +3.77% | 50 | 52% | 5,474 |
| benchmark_smallcap | 203,945 | +1.97% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,216 | -0.39% | 1 | 100% | 255 |
| snake_abs_conv | 199,035 | -0.48% | 1 | 100% | 255 |
| snake_viper_wild | 197,588 | -1.21% | 19 | 42% | 3,269 |
| snake_viper_tick | 193,046 | -3.48% | 18 | 39% | 3,056 |
| snake_anaconda | 192,158 | -3.92% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,849 | -13.57% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,962 (-4.52%).

Profit on 2026-12-07:

| Strategy | Rs | % |
|:---|---:|---:|
| gold | +4,225 | +2.51% |
| oracle | +3,106 | +1.46% |
| random_hold | +2,376 | +1.13% |
| unified | +1,244 | +0.55% |
| intramonth | +674 | +0.31% |
| benchmark | +199 | +0.09% |
| benchmark_smallcap | +157 | +0.08% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraweek | -136 | -0.07% |
| snake_viper_tick | -603 | -0.31% |
| snake_viper_wild | -649 | -0.33% |
| snake_anaconda | -1,478 | -0.76% |
| snake_abs_exit_conv | -2,162 | -1.03% |
| snake_abs_conv | -2,370 | -1.18% |
| snake_abs | -2,376 | -1.18% |
| snake_abs_exit | -2,572 | -1.21% |

Average per day so far: unified Rs +592, benchmark Rs +523, intramonth Rs +349, oracle Rs +341, random_hold Rs +278, snake_abs_exit Rs +228, snake_abs_exit_conv Rs +188, intraweek Rs +157, benchmark_smallcap Rs +90, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -17, snake_abs_conv Rs -21, snake_viper_wild Rs -60, snake_anaconda Rs -182, snake_viper_tick Rs -188, nifty_calls Rs -220, snake_nonews Rs -241, snake Rs -258, gold Rs -566

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.