# Paper trading report

Updated 2026-12-07 12:49 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,085 | +14.04% | 0 | - | 236 |
| benchmark | 224,893 | +12.45% | 0 | - | 237 |
| intramonth | 216,640 | +8.32% | 0 | - | 235 |
| oracle | 216,641 | +8.32% | 0 | - | 233 |
| random_hold | 212,188 | +6.09% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,060 | +5.03% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,202 | +4.10% | 3 | 67% | 414 |
| intraweek | 207,106 | +3.55% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,226 | +2.11% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,578 | -0.21% | 1 | 100% | 255 |
| snake_abs_conv | 199,389 | -0.30% | 1 | 100% | 255 |
| snake_viper_wild | 196,230 | -1.89% | 19 | 42% | 3,269 |
| snake_anaconda | 192,204 | -3.90% | 3 | 33% | 374 |
| snake_viper_tick | 191,729 | -4.14% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,474 | -13.26% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,796 (-4.60%).

Profit on 2026-12-07:

| Strategy | Rs | % |
|:---|---:|---:|
| gold | +4,850 | +2.88% |
| oracle | +3,386 | +1.59% |
| random_hold | +1,221 | +0.58% |
| unified | +918 | +0.40% |
| intramonth | +552 | +0.26% |
| benchmark_smallcap | +437 | +0.21% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| benchmark | -31 | -0.01% |
| intraweek | -576 | -0.28% |
| snake_anaconda | -1,432 | -0.74% |
| snake_viper_tick | -1,921 | -0.99% |
| snake_viper_wild | -2,008 | -1.01% |
| snake_abs | -2,014 | -1.00% |
| snake_abs_conv | -2,015 | -1.00% |
| snake_abs_exit_conv | -2,418 | -1.15% |
| snake_abs_exit | -2,753 | -1.29% |

Average per day so far: unified Rs +585, benchmark Rs +519, oracle Rs +347, intramonth Rs +347, random_hold Rs +254, snake_abs_exit Rs +224, snake_abs_exit_conv Rs +182, intraweek Rs +148, benchmark_smallcap Rs +96, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -9, snake_abs_conv Rs -14, snake_viper_wild Rs -94, snake_anaconda Rs -181, nifty_calls Rs -220, snake_viper_tick Rs -224, snake_nonews Rs -241, snake Rs -258, gold Rs -553

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.