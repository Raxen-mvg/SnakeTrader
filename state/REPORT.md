# Paper trading report

Updated 2026-11-30 12:58 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 225,987 | +12.99% | 0 | - | 237 |
| unified | 225,428 | +12.71% | 0 | - | 236 |
| intramonth | 212,710 | +6.36% | 0 | - | 235 |
| oracle | 212,597 | +6.30% | 0 | - | 233 |
| random_hold | 210,652 | +5.33% | 14 | 71% | 1,093 |
| intraweek | 207,306 | +3.65% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 204,999 | +2.50% | 2 | 50% | 345 |
| nifty_calls | 204,780 | +2.39% | 3 | 33% | 231 |
| snake_abs_exit | 204,202 | +2.10% | 2 | 50% | 345 |
| benchmark_smallcap | 203,194 | +1.60% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,765 | -0.62% | 1 | 100% | 255 |
| snake_abs_conv | 198,585 | -0.71% | 1 | 100% | 255 |
| snake_viper_wild | 196,345 | -1.83% | 17 | 47% | 2,973 |
| snake_anaconda | 191,856 | -4.07% | 3 | 33% | 374 |
| snake_viper_tick | 191,679 | -4.16% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,348 | -15.33% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,459 (-5.27%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,490 | +1.81% |
| nifty_calls | +2,944 | +1.46% |
| benchmark | +2,547 | +1.14% |
| snake_viper_tick | +2,102 | +1.11% |
| unified | +1,963 | +0.88% |
| benchmark_smallcap | +1,749 | +0.87% |
| intramonth | +1,548 | +0.73% |
| oracle | +997 | +0.47% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_abs_exit | -91 | -0.04% |
| intraweek | -589 | -0.28% |
| random_hold | -714 | -0.34% |
| snake_abs_conv | -928 | -0.47% |
| snake_abs | -938 | -0.47% |
| snake_anaconda | -1,168 | -0.60% |
| gold | -1,282 | -0.75% |
| snake_abs_exit_conv | -1,536 | -0.74% |

Average per day so far: benchmark Rs +604, unified Rs +591, intramonth Rs +296, oracle Rs +293, random_hold Rs +248, intraweek Rs +170, snake_abs_exit_conv Rs +125, nifty_calls Rs +111, snake_abs_exit Rs +105, benchmark_smallcap Rs +82, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -30, snake_abs_conv Rs -35, snake_viper_wild Rs -104, snake_anaconda Rs -214, snake_viper_tick Rs -260, snake_nonews Rs -270, snake Rs -289, gold Rs -713

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.