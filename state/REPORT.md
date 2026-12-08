# Paper trading report

Updated 2026-12-08 13:55 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,807 | +14.40% | 0 | - | 236 |
| benchmark | 227,241 | +13.62% | 0 | - | 237 |
| oracle | 217,512 | +8.76% | 0 | - | 233 |
| intramonth | 217,447 | +8.72% | 0 | - | 235 |
| random_hold | 212,346 | +6.17% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,305 | +5.65% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,084 | +4.04% | 3 | 67% | 414 |
| intraweek | 206,963 | +3.48% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,235 | +2.62% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,873 | -0.56% | 1 | 100% | 255 |
| snake_abs_conv | 198,678 | -0.66% | 1 | 100% | 255 |
| snake_viper_wild | 197,828 | -1.09% | 19 | 42% | 3,269 |
| snake_viper_tick | 193,207 | -3.40% | 18 | 39% | 3,056 |
| snake_anaconda | 192,350 | -3.83% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,786 | -13.11% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,404 (-4.30%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,431 | +0.63% |
| snake_viper_wild | +1,221 | +0.62% |
| snake_viper_tick | +1,144 | +0.60% |
| benchmark_smallcap | +717 | +0.35% |
| snake_abs_exit | +539 | +0.26% |
| intramonth | +317 | +0.15% |
| oracle | +258 | +0.12% |
| unified | +200 | +0.09% |
| snake_anaconda | +102 | +0.05% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_abs | -131 | -0.07% |
| snake_abs_conv | -135 | -0.07% |
| snake_abs_exit_conv | -311 | -0.15% |
| random_hold | -567 | -0.27% |
| intraweek | -587 | -0.28% |
| gold | -658 | -0.38% |

Average per day so far: unified Rs +588, benchmark Rs +556, oracle Rs +357, intramonth Rs +356, random_hold Rs +252, snake_abs_exit Rs +246, snake_abs_exit_conv Rs +176, intraweek Rs +142, benchmark_smallcap Rs +116, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -24, snake_abs_conv Rs -29, snake_viper_wild Rs -53, snake_anaconda Rs -174, snake_viper_tick Rs -179, nifty_calls Rs -215, snake_nonews Rs -236, snake Rs -253, gold Rs -535

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.