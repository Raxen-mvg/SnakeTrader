# Paper trading report

Updated 2026-12-11 13:10 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,155 | +13.08% | 0 | - | 237 |
| unified | 221,330 | +10.66% | 0 | - | 236 |
| oracle | 215,738 | +7.87% | 1 | 0% | 279 |
| intramonth | 212,478 | +6.24% | 0 | - | 235 |
| random_hold | 212,177 | +6.09% | 16 | 69% | 1,247 |
| snake_abs_exit | 210,933 | +5.47% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,903 | +3.95% | 3 | 67% | 414 |
| intraweek | 207,189 | +3.59% | 50 | 52% | 5,474 |
| benchmark_smallcap | 203,755 | +1.88% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,296 | -0.35% | 1 | 100% | 255 |
| snake_abs_conv | 199,120 | -0.44% | 1 | 100% | 255 |
| snake_anaconda | 192,737 | -3.63% | 3 | 33% | 374 |
| snake_viper_wild | 192,522 | -3.74% | 19 | 42% | 3,269 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake_viper_tick | 188,076 | -5.96% | 18 | 39% | 3,056 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,676 | -15.16% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,265 (-5.87%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,480 | +1.84% |
| snake_viper_tick | +3,378 | +1.83% |
| benchmark | +1,148 | +0.51% |
| intraweek | +456 | +0.22% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_abs_exit_conv | -221 | -0.11% |
| random_hold | -375 | -0.18% |
| snake_abs_exit | -384 | -0.18% |
| benchmark_smallcap | -874 | -0.43% |
| snake_anaconda | -999 | -0.52% |
| snake_abs | -1,144 | -0.57% |
| snake_abs_conv | -1,162 | -0.58% |
| oracle | -1,259 | -0.58% |
| gold | -3,699 | -2.13% |
| intramonth | -4,036 | -1.86% |
| unified | -4,618 | -2.04% |

Average per day so far: benchmark Rs +503, unified Rs +410, oracle Rs +303, intramonth Rs +240, random_hold Rs +234, snake_abs_exit Rs +223, snake_abs_exit_conv Rs +161, intraweek Rs +138, benchmark_smallcap Rs +78, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -14, snake_abs_conv Rs -18, snake_anaconda Rs -155, snake_viper_wild Rs -170, nifty_calls Rs -203, snake_nonews Rs -222, snake Rs -238, snake_viper_tick Rs -291, gold Rs -583

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.