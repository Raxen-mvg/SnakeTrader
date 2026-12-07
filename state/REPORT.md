# Paper trading report

Updated 2026-12-07 12:31 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,270 | +14.13% | 0 | - | 236 |
| benchmark | 224,801 | +12.40% | 0 | - | 237 |
| intramonth | 216,865 | +8.43% | 0 | - | 235 |
| oracle | 216,600 | +8.30% | 0 | - | 233 |
| random_hold | 212,397 | +6.20% | 15 | 73% | 1,219 |
| snake_abs_exit | 209,774 | +4.89% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,000 | +4.00% | 3 | 67% | 414 |
| intraweek | 207,147 | +3.57% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,226 | +2.11% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,019 | -0.49% | 1 | 100% | 255 |
| snake_abs_conv | 198,827 | -0.59% | 1 | 100% | 255 |
| snake_viper_wild | 196,836 | -1.58% | 19 | 42% | 3,269 |
| snake_viper_tick | 192,317 | -3.84% | 18 | 39% | 3,056 |
| snake_anaconda | 191,867 | -4.07% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,589 | -13.21% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,900 (-4.55%).

Profit on 2026-12-07:

| Strategy | Rs | % |
|:---|---:|---:|
| gold | +4,965 | +2.94% |
| oracle | +3,346 | +1.57% |
| random_hold | +1,429 | +0.68% |
| unified | +1,102 | +0.48% |
| intramonth | +777 | +0.36% |
| benchmark_smallcap | +437 | +0.21% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| benchmark | -122 | -0.05% |
| intraweek | -535 | -0.26% |
| snake_viper_tick | -1,332 | -0.69% |
| snake_viper_wild | -1,402 | -0.71% |
| snake_anaconda | -1,769 | -0.91% |
| snake_abs | -2,574 | -1.28% |
| snake_abs_conv | -2,577 | -1.28% |
| snake_abs_exit_conv | -2,620 | -1.24% |
| snake_abs_exit | -3,039 | -1.43% |

Average per day so far: unified Rs +589, benchmark Rs +517, intramonth Rs +351, oracle Rs +346, random_hold Rs +258, snake_abs_exit Rs +217, snake_abs_exit_conv Rs +178, intraweek Rs +149, benchmark_smallcap Rs +96, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -21, snake_abs_conv Rs -26, snake_viper_wild Rs -79, snake_anaconda Rs -189, snake_viper_tick Rs -208, nifty_calls Rs -220, snake_nonews Rs -241, snake Rs -258, gold Rs -550

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.