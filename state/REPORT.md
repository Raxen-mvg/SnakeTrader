# Paper trading report

Updated 2026-12-07 12:46 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,124 | +14.06% | 0 | - | 236 |
| benchmark | 224,969 | +12.48% | 0 | - | 237 |
| oracle | 216,691 | +8.35% | 0 | - | 233 |
| intramonth | 216,676 | +8.34% | 0 | - | 235 |
| random_hold | 212,425 | +6.21% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,386 | +5.19% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,087 | +4.04% | 3 | 67% | 414 |
| intraweek | 207,235 | +3.62% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,349 | +2.17% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,853 | -0.07% | 1 | 100% | 255 |
| snake_abs_conv | 199,667 | -0.17% | 1 | 100% | 255 |
| snake_viper_wild | 194,984 | -2.51% | 19 | 42% | 3,269 |
| snake_anaconda | 192,484 | -3.76% | 3 | 33% | 374 |
| snake_viper_tick | 190,502 | -4.75% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,507 | -13.25% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,872 (-4.56%).

Profit on 2026-12-07:

| Strategy | Rs | % |
|:---|---:|---:|
| gold | +4,883 | +2.90% |
| oracle | +3,436 | +1.61% |
| random_hold | +1,457 | +0.69% |
| unified | +957 | +0.42% |
| intramonth | +589 | +0.27% |
| benchmark_smallcap | +561 | +0.28% |
| benchmark | +46 | +0.02% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraweek | -447 | -0.21% |
| snake_anaconda | -1,152 | -0.59% |
| snake_abs_conv | -1,738 | -0.86% |
| snake_abs | -1,739 | -0.86% |
| snake_abs_exit | -2,428 | -1.14% |
| snake_abs_exit_conv | -2,534 | -1.20% |
| snake_viper_tick | -3,147 | -1.62% |
| snake_viper_wild | -3,254 | -1.64% |

Average per day so far: unified Rs +586, benchmark Rs +520, oracle Rs +348, intramonth Rs +347, random_hold Rs +259, snake_abs_exit Rs +231, snake_abs_exit_conv Rs +180, intraweek Rs +151, benchmark_smallcap Rs +99, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -3, snake_abs_conv Rs -7, snake_viper_wild Rs -125, snake_anaconda Rs -175, nifty_calls Rs -220, snake_nonews Rs -241, snake_viper_tick Rs -257, snake Rs -258, gold Rs -552

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.