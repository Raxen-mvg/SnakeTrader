# Paper trading report

Updated 2026-12-09 13:31 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,603 | +14.30% | 0 | - | 236 |
| benchmark | 226,056 | +13.03% | 0 | - | 237 |
| intramonth | 217,328 | +8.66% | 0 | - | 235 |
| oracle | 216,110 | +8.05% | 1 | 0% | 279 |
| random_hold | 213,070 | +6.54% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,119 | +5.06% | 2 | 50% | 345 |
| intraweek | 208,408 | +4.20% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 206,679 | +3.34% | 3 | 67% | 414 |
| benchmark_smallcap | 205,672 | +2.84% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 197,708 | -1.15% | 1 | 100% | 255 |
| snake_abs_conv | 197,516 | -1.24% | 1 | 100% | 255 |
| snake_viper_wild | 194,905 | -2.55% | 19 | 42% | 3,269 |
| snake_anaconda | 190,735 | -4.63% | 3 | 33% | 374 |
| snake_viper_tick | 190,369 | -4.82% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,915 | -13.54% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,224 (-4.39%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,271 | +0.61% |
| benchmark_smallcap | +785 | +0.38% |
| random_hold | +508 | +0.24% |
| gold_trend | +0 | +0.00% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| unified | -197 | -0.09% |
| intramonth | -208 | -0.10% |
| benchmark | -666 | -0.29% |
| gold | -773 | -0.45% |
| snake_abs | -852 | -0.43% |
| snake_abs_conv | -852 | -0.43% |
| snake_abs_exit | -910 | -0.43% |
| snake_abs_exit_conv | -973 | -0.47% |
| snake_viper_tick | -1,309 | -0.68% |
| snake_viper_wild | -1,355 | -0.69% |
| oracle | -1,384 | -0.64% |
| snake_anaconda | -1,548 | -0.81% |

Average per day so far: unified Rs +572, benchmark Rs +521, intramonth Rs +347, oracle Rs +322, random_hold Rs +261, snake_abs_exit Rs +215, intraweek Rs +168, snake_abs_exit_conv Rs +142, benchmark_smallcap Rs +123, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -48, snake_abs_conv Rs -53, snake_viper_wild Rs -121, snake_anaconda Rs -206, nifty_calls Rs -211, snake_nonews Rs -231, snake_viper_tick Rs -247, snake Rs -248, gold Rs -542

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.