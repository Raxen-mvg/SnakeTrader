# Paper trading report

Updated 2026-12-09 12:10 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,543 | +14.27% | 0 | - | 236 |
| benchmark | 226,530 | +13.27% | 0 | - | 237 |
| intramonth | 217,407 | +8.70% | 0 | - | 235 |
| oracle | 216,357 | +8.18% | 1 | 0% | 279 |
| random_hold | 213,031 | +6.52% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,402 | +5.70% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,803 | +3.90% | 3 | 67% | 414 |
| intraweek | 207,794 | +3.90% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,661 | +2.83% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,734 | -0.63% | 1 | 100% | 255 |
| snake_abs_conv | 198,542 | -0.73% | 1 | 100% | 255 |
| snake_viper_wild | 195,274 | -2.36% | 19 | 42% | 3,269 |
| snake_anaconda | 191,751 | -4.12% | 3 | 33% | 374 |
| snake_viper_tick | 190,719 | -4.64% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,570 | -13.71% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,298 (-4.35%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark_smallcap | +773 | +0.38% |
| intraweek | +657 | +0.32% |
| random_hold | +469 | +0.22% |
| snake_abs_exit | +372 | +0.18% |
| snake_abs | +174 | +0.09% |
| snake_abs_conv | +173 | +0.09% |
| snake_abs_exit_conv | +151 | +0.07% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| intramonth | -129 | -0.06% |
| benchmark | -191 | -0.08% |
| unified | -257 | -0.11% |
| snake_anaconda | -532 | -0.28% |
| snake_viper_tick | -959 | -0.50% |
| snake_viper_wild | -986 | -0.50% |
| gold | -1,118 | -0.64% |
| oracle | -1,137 | -0.52% |

Average per day so far: unified Rs +571, benchmark Rs +531, intramonth Rs +348, oracle Rs +327, random_hold Rs +261, snake_abs_exit Rs +243, snake_abs_exit_conv Rs +166, intraweek Rs +156, benchmark_smallcap Rs +123, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -26, snake_abs_conv Rs -31, snake_viper_wild Rs -113, snake_anaconda Rs -183, nifty_calls Rs -211, snake_nonews Rs -231, snake_viper_tick Rs -238, snake Rs -248, gold Rs -549

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.