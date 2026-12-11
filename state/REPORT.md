# Paper trading report

Updated 2026-12-11 13:01 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,170 | +13.09% | 0 | - | 237 |
| unified | 221,236 | +10.62% | 0 | - | 236 |
| oracle | 215,827 | +7.91% | 1 | 0% | 279 |
| intramonth | 212,317 | +6.16% | 0 | - | 235 |
| random_hold | 212,207 | +6.10% | 16 | 69% | 1,247 |
| snake_abs_exit | 211,140 | +5.57% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,032 | +4.02% | 3 | 67% | 414 |
| intraweek | 207,124 | +3.56% | 50 | 52% | 5,474 |
| benchmark_smallcap | 203,699 | +1.85% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,543 | -0.23% | 1 | 100% | 255 |
| snake_abs_conv | 199,371 | -0.32% | 1 | 100% | 255 |
| snake_anaconda | 192,987 | -3.51% | 3 | 33% | 374 |
| snake_viper_wild | 191,562 | -4.22% | 19 | 42% | 3,269 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| snake_viper_tick | 187,142 | -6.43% | 18 | 39% | 3,056 |
| gold | 169,578 | -15.21% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,225 (-5.89%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +2,520 | +1.33% |
| snake_viper_tick | +2,444 | +1.32% |
| benchmark | +1,163 | +0.52% |
| intraweek | +391 | +0.19% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_abs_exit_conv | -92 | -0.04% |
| snake_abs_exit | -177 | -0.08% |
| random_hold | -345 | -0.16% |
| snake_anaconda | -749 | -0.39% |
| snake_abs | -897 | -0.45% |
| snake_abs_conv | -911 | -0.46% |
| benchmark_smallcap | -930 | -0.46% |
| oracle | -1,170 | -0.54% |
| gold | -3,798 | -2.19% |
| intramonth | -4,197 | -1.94% |
| unified | -4,712 | -2.08% |

Average per day so far: benchmark Rs +503, unified Rs +408, oracle Rs +304, intramonth Rs +237, random_hold Rs +235, snake_abs_exit Rs +227, snake_abs_exit_conv Rs +164, intraweek Rs +137, benchmark_smallcap Rs +77, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -9, snake_abs_conv Rs -13, snake_anaconda Rs -149, snake_viper_wild Rs -192, nifty_calls Rs -203, snake_nonews Rs -222, snake Rs -238, snake_viper_tick Rs -314, gold Rs -585

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.