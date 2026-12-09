# Paper trading report

Updated 2026-12-09 11:58 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,352 | +14.18% | 0 | - | 236 |
| benchmark | 226,759 | +13.38% | 0 | - | 237 |
| intramonth | 217,210 | +8.61% | 0 | - | 235 |
| oracle | 216,279 | +8.14% | 1 | 0% | 279 |
| random_hold | 212,417 | +6.21% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,715 | +5.86% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,873 | +3.94% | 3 | 67% | 414 |
| intraweek | 207,298 | +3.65% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,694 | +2.85% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,966 | -0.52% | 1 | 100% | 255 |
| snake_abs_conv | 198,776 | -0.61% | 1 | 100% | 255 |
| snake_viper_wild | 194,748 | -2.63% | 19 | 42% | 3,269 |
| snake_anaconda | 192,084 | -3.96% | 3 | 33% | 374 |
| snake_viper_tick | 190,190 | -4.91% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,619 | -13.69% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,132 (-4.43%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark_smallcap | +807 | +0.39% |
| snake_abs_exit | +685 | +0.33% |
| snake_abs_conv | +407 | +0.20% |
| snake_abs | +406 | +0.20% |
| snake_abs_exit_conv | +221 | +0.11% |
| intraweek | +162 | +0.08% |
| benchmark | +38 | +0.02% |
| statarb | +0 | +0.00% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| random_hold | -145 | -0.07% |
| snake_anaconda | -199 | -0.10% |
| intramonth | -326 | -0.15% |
| unified | -448 | -0.20% |
| gold | -1,069 | -0.61% |
| oracle | -1,215 | -0.56% |
| snake_viper_tick | -1,488 | -0.78% |
| snake_viper_wild | -1,512 | -0.77% |

Average per day so far: unified Rs +567, benchmark Rs +535, intramonth Rs +344, oracle Rs +326, snake_abs_exit Rs +249, random_hold Rs +248, snake_abs_exit_conv Rs +168, intraweek Rs +146, benchmark_smallcap Rs +124, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -22, snake_abs_conv Rs -26, snake_viper_wild Rs -125, snake_anaconda Rs -176, nifty_calls Rs -211, snake_nonews Rs -231, snake Rs -248, snake_viper_tick Rs -252, gold Rs -548

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.