# Paper trading report

Updated 2026-12-08 13:28 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,852 | +14.43% | 0 | - | 236 |
| benchmark | 227,295 | +13.65% | 0 | - | 237 |
| oracle | 217,654 | +8.83% | 0 | - | 233 |
| intramonth | 217,536 | +8.77% | 0 | - | 235 |
| random_hold | 212,342 | +6.17% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,543 | +5.27% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,190 | +3.60% | 3 | 67% | 414 |
| intraweek | 206,981 | +3.49% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,470 | +2.73% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,961 | -1.02% | 19 | 42% | 3,269 |
| snake_abs | 197,928 | -1.04% | 1 | 100% | 255 |
| snake_abs_conv | 197,726 | -1.14% | 1 | 100% | 255 |
| snake_viper_tick | 193,330 | -3.33% | 18 | 39% | 3,056 |
| snake_anaconda | 191,417 | -4.29% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,786 | -13.11% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,486 (-4.26%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,484 | +0.66% |
| snake_viper_wild | +1,355 | +0.69% |
| snake_viper_tick | +1,267 | +0.66% |
| benchmark_smallcap | +953 | +0.47% |
| intramonth | +406 | +0.19% |
| oracle | +400 | +0.18% |
| unified | +245 | +0.11% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_abs_exit | -222 | -0.10% |
| intraweek | -570 | -0.28% |
| random_hold | -571 | -0.27% |
| gold | -658 | -0.38% |
| snake_anaconda | -832 | -0.43% |
| snake_abs | -1,077 | -0.54% |
| snake_abs_conv | -1,087 | -0.55% |
| snake_abs_exit_conv | -1,206 | -0.58% |

Average per day so far: unified Rs +589, benchmark Rs +557, oracle Rs +360, intramonth Rs +358, random_hold Rs +252, snake_abs_exit Rs +229, snake_abs_exit_conv Rs +156, intraweek Rs +142, benchmark_smallcap Rs +122, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -44, snake_abs_conv Rs -49, snake_viper_wild Rs -50, snake_viper_tick Rs -176, snake_anaconda Rs -195, nifty_calls Rs -215, snake_nonews Rs -236, snake Rs -253, gold Rs -535

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.