# Paper trading report

Updated 2026-12-09 13:40 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,451 | +14.23% | 0 | - | 236 |
| benchmark | 225,971 | +12.99% | 0 | - | 237 |
| intramonth | 217,154 | +8.58% | 0 | - | 235 |
| oracle | 215,906 | +7.95% | 1 | 0% | 279 |
| random_hold | 213,054 | +6.53% | 15 | 73% | 1,219 |
| snake_abs_exit | 209,780 | +4.89% | 2 | 50% | 345 |
| intraweek | 208,272 | +4.14% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 206,423 | +3.21% | 3 | 67% | 414 |
| benchmark_smallcap | 205,593 | +2.80% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 197,412 | -1.29% | 1 | 100% | 255 |
| snake_abs_conv | 197,220 | -1.39% | 1 | 100% | 255 |
| snake_viper_wild | 195,199 | -2.40% | 19 | 42% | 3,269 |
| snake_viper_tick | 190,657 | -4.67% | 18 | 39% | 3,056 |
| snake_anaconda | 190,374 | -4.81% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,948 | -13.53% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,106 (-4.45%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,135 | +0.55% |
| benchmark_smallcap | +706 | +0.34% |
| random_hold | +492 | +0.23% |
| gold_trend | +0 | +0.00% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| unified | -349 | -0.15% |
| intramonth | -382 | -0.18% |
| gold | -740 | -0.43% |
| benchmark | -750 | -0.33% |
| snake_viper_tick | -1,021 | -0.53% |
| snake_viper_wild | -1,060 | -0.54% |
| snake_abs | -1,148 | -0.58% |
| snake_abs_conv | -1,149 | -0.58% |
| snake_abs_exit_conv | -1,229 | -0.59% |
| snake_abs_exit | -1,250 | -0.59% |
| oracle | -1,588 | -0.73% |
| snake_anaconda | -1,909 | -0.99% |

Average per day so far: unified Rs +569, benchmark Rs +519, intramonth Rs +343, oracle Rs +318, random_hold Rs +261, snake_abs_exit Rs +208, intraweek Rs +165, snake_abs_exit_conv Rs +137, benchmark_smallcap Rs +122, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -54, snake_abs_conv Rs -59, snake_viper_wild Rs -114, nifty_calls Rs -211, snake_anaconda Rs -214, snake_nonews Rs -231, snake_viper_tick Rs -240, snake Rs -248, gold Rs -541

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.