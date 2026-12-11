# Paper trading report

Updated 2026-12-11 13:31 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,224 | +13.11% | 0 | - | 237 |
| unified | 221,678 | +10.84% | 0 | - | 236 |
| oracle | 215,506 | +7.75% | 1 | 0% | 279 |
| intramonth | 212,802 | +6.40% | 0 | - | 235 |
| random_hold | 212,493 | +6.25% | 16 | 69% | 1,247 |
| snake_abs_exit | 211,145 | +5.57% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,051 | +4.03% | 3 | 67% | 414 |
| intraweek | 207,504 | +3.75% | 50 | 52% | 5,474 |
| benchmark_smallcap | 203,755 | +1.88% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,491 | -0.26% | 1 | 100% | 255 |
| snake_abs_conv | 199,314 | -0.34% | 1 | 100% | 255 |
| snake_viper_wild | 192,740 | -3.63% | 19 | 42% | 3,269 |
| snake_anaconda | 192,655 | -3.67% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake_viper_tick | 188,286 | -5.86% | 18 | 39% | 3,056 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 170,745 | -14.63% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,420 (-5.79%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,698 | +1.96% |
| snake_viper_tick | +3,588 | +1.94% |
| benchmark | +1,216 | +0.54% |
| intraweek | +771 | +0.37% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| random_hold | -59 | -0.03% |
| snake_abs_exit_conv | -73 | -0.04% |
| snake_abs_exit | -172 | -0.08% |
| benchmark_smallcap | -874 | -0.43% |
| snake_abs | -950 | -0.47% |
| snake_abs_conv | -968 | -0.48% |
| snake_anaconda | -1,080 | -0.56% |
| oracle | -1,491 | -0.69% |
| gold | -2,630 | -1.52% |
| intramonth | -3,712 | -1.71% |
| unified | -4,270 | -1.89% |

Average per day so far: benchmark Rs +504, unified Rs +417, oracle Rs +298, intramonth Rs +246, random_hold Rs +240, snake_abs_exit Rs +227, snake_abs_exit_conv Rs +164, intraweek Rs +144, benchmark_smallcap Rs +78, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -10, snake_abs_conv Rs -14, snake_anaconda Rs -156, snake_viper_wild Rs -165, nifty_calls Rs -203, snake_nonews Rs -222, snake Rs -238, snake_viper_tick Rs -286, gold Rs -563

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.