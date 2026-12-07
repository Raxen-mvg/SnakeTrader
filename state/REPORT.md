# Paper trading report

Updated 2026-12-07 11:52 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,260 | +14.13% | 0 | - | 236 |
| benchmark | 224,923 | +12.46% | 0 | - | 237 |
| intramonth | 216,599 | +8.30% | 0 | - | 235 |
| oracle | 216,312 | +8.16% | 0 | - | 233 |
| random_hold | 213,036 | +6.52% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,071 | +5.04% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,842 | +3.92% | 3 | 67% | 414 |
| intraweek | 207,421 | +3.71% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,024 | +2.01% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,053 | -0.47% | 1 | 100% | 255 |
| snake_abs_conv | 198,872 | -0.56% | 1 | 100% | 255 |
| snake_viper_wild | 195,428 | -2.29% | 19 | 42% | 3,269 |
| snake_anaconda | 192,144 | -3.93% | 3 | 33% | 374 |
| snake_viper_tick | 190,933 | -4.53% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,260 | -13.37% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,855 (-4.57%).

Profit on 2026-12-07:

| Strategy | Rs | % |
|:---|---:|---:|
| gold | +4,636 | +2.75% |
| oracle | +3,057 | +1.43% |
| random_hold | +2,069 | +0.98% |
| unified | +1,093 | +0.48% |
| intramonth | +511 | +0.24% |
| benchmark_smallcap | +235 | +0.12% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| benchmark | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraweek | -261 | -0.13% |
| snake_anaconda | -1,492 | -0.77% |
| snake_abs_conv | -2,532 | -1.26% |
| snake_abs | -2,540 | -1.26% |
| snake_viper_tick | -2,716 | -1.40% |
| snake_abs_exit | -2,742 | -1.29% |
| snake_abs_exit_conv | -2,779 | -1.32% |
| snake_viper_wild | -2,809 | -1.42% |

Average per day so far: unified Rs +589, benchmark Rs +519, intramonth Rs +346, oracle Rs +340, random_hold Rs +272, snake_abs_exit Rs +224, snake_abs_exit_conv Rs +174, intraweek Rs +155, benchmark_smallcap Rs +91, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -21, snake_abs_conv Rs -25, snake_viper_wild Rs -114, snake_anaconda Rs -183, nifty_calls Rs -220, snake_nonews Rs -241, snake_viper_tick Rs -245, snake Rs -258, gold Rs -557

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.