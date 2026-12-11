# Paper trading report

Updated 2026-12-11 13:49 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,193 | +13.10% | 0 | - | 237 |
| unified | 222,662 | +11.33% | 0 | - | 236 |
| oracle | 216,247 | +8.12% | 1 | 0% | 279 |
| intramonth | 213,234 | +6.62% | 0 | - | 235 |
| random_hold | 212,720 | +6.36% | 16 | 69% | 1,247 |
| snake_abs_exit | 210,830 | +5.42% | 2 | 50% | 345 |
| intraweek | 207,816 | +3.91% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,769 | +3.88% | 3 | 67% | 414 |
| benchmark_smallcap | 203,889 | +1.95% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,262 | -0.37% | 1 | 100% | 255 |
| snake_abs_conv | 199,082 | -0.46% | 1 | 100% | 255 |
| snake_viper_wild | 192,702 | -3.65% | 19 | 42% | 3,269 |
| snake_anaconda | 192,650 | -3.67% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake_viper_tick | 188,250 | -5.88% | 18 | 39% | 3,056 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 170,482 | -14.76% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,881 (-5.56%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,660 | +1.94% |
| snake_viper_tick | +3,552 | +1.92% |
| benchmark | +1,186 | +0.53% |
| intraweek | +1,082 | +0.52% |
| random_hold | +169 | +0.08% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_abs_exit_conv | -355 | -0.17% |
| snake_abs_exit | -487 | -0.23% |
| benchmark_smallcap | -740 | -0.36% |
| oracle | -750 | -0.35% |
| snake_anaconda | -1,086 | -0.56% |
| snake_abs | -1,179 | -0.59% |
| snake_abs_conv | -1,199 | -0.60% |
| gold | -2,893 | -1.67% |
| intramonth | -3,280 | -1.51% |
| unified | -3,286 | -1.45% |

Average per day so far: benchmark Rs +504, unified Rs +436, oracle Rs +312, intramonth Rs +255, random_hold Rs +245, snake_abs_exit Rs +221, snake_abs_exit_conv Rs +159, intraweek Rs +150, benchmark_smallcap Rs +81, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -15, snake_abs_conv Rs -19, snake_anaconda Rs -156, snake_viper_wild Rs -166, nifty_calls Rs -203, snake_nonews Rs -222, snake Rs -238, snake_viper_tick Rs -287, gold Rs -568

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.