# Paper trading report

Updated 2026-12-09 12:55 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,473 | +14.24% | 0 | - | 236 |
| benchmark | 226,507 | +13.25% | 0 | - | 237 |
| intramonth | 217,307 | +8.65% | 0 | - | 235 |
| oracle | 215,986 | +7.99% | 1 | 0% | 279 |
| random_hold | 213,040 | +6.52% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,396 | +5.20% | 2 | 50% | 345 |
| intraweek | 208,246 | +4.12% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,080 | +3.54% | 3 | 67% | 414 |
| benchmark_smallcap | 205,963 | +2.98% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,031 | -0.98% | 1 | 100% | 255 |
| snake_abs_conv | 197,840 | -1.08% | 1 | 100% | 255 |
| snake_viper_wild | 194,985 | -2.51% | 19 | 42% | 3,269 |
| snake_anaconda | 191,035 | -4.48% | 3 | 33% | 374 |
| snake_viper_tick | 190,453 | -4.77% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,652 | -13.67% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,220 (-4.39%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,109 | +0.54% |
| benchmark_smallcap | +1,076 | +0.53% |
| random_hold | +479 | +0.23% |
| gold_trend | +0 | +0.00% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| benchmark | -214 | -0.09% |
| intramonth | -229 | -0.10% |
| unified | -327 | -0.14% |
| snake_abs_conv | -528 | -0.27% |
| snake_abs | -529 | -0.27% |
| snake_abs_exit_conv | -572 | -0.28% |
| snake_abs_exit | -634 | -0.30% |
| gold | -1,036 | -0.60% |
| snake_viper_tick | -1,225 | -0.64% |
| snake_anaconda | -1,248 | -0.65% |
| snake_viper_wild | -1,274 | -0.65% |
| oracle | -1,508 | -0.69% |

Average per day so far: unified Rs +569, benchmark Rs +530, intramonth Rs +346, oracle Rs +320, random_hold Rs +261, snake_abs_exit Rs +221, intraweek Rs +165, snake_abs_exit_conv Rs +151, benchmark_smallcap Rs +130, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -41, snake_abs_conv Rs -46, snake_viper_wild Rs -119, snake_anaconda Rs -199, nifty_calls Rs -211, snake_nonews Rs -231, snake_viper_tick Rs -245, snake Rs -248, gold Rs -547

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.