# Paper trading report

Updated 2026-12-11 14:10 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,545 | +13.27% | 0 | - | 237 |
| unified | 222,855 | +11.43% | 0 | - | 236 |
| oracle | 216,235 | +8.12% | 1 | 0% | 279 |
| intramonth | 213,164 | +6.58% | 0 | - | 235 |
| random_hold | 212,937 | +6.47% | 16 | 69% | 1,247 |
| snake_abs_exit | 211,123 | +5.56% | 2 | 50% | 345 |
| intraweek | 207,883 | +3.94% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,290 | +3.65% | 3 | 67% | 414 |
| benchmark_smallcap | 204,158 | +2.08% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,594 | -0.20% | 1 | 100% | 255 |
| snake_abs_conv | 199,417 | -0.29% | 1 | 100% | 255 |
| snake_anaconda | 193,039 | -3.48% | 3 | 33% | 374 |
| snake_viper_wild | 189,739 | -5.13% | 19 | 42% | 3,269 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| snake_viper_tick | 185,347 | -7.33% | 18 | 39% | 3,056 |
| gold | 170,729 | -14.64% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,978 (-5.51%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,538 | +0.68% |
| intraweek | +1,150 | +0.56% |
| snake_viper_wild | +697 | +0.37% |
| snake_viper_tick | +649 | +0.35% |
| random_hold | +385 | +0.18% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_abs_exit | -194 | -0.09% |
| benchmark_smallcap | -471 | -0.23% |
| snake_anaconda | -696 | -0.36% |
| oracle | -762 | -0.35% |
| snake_abs_exit_conv | -834 | -0.40% |
| snake_abs | -846 | -0.42% |
| snake_abs_conv | -864 | -0.43% |
| gold | -2,647 | -1.53% |
| unified | -3,092 | -1.37% |
| intramonth | -3,350 | -1.55% |

Average per day so far: benchmark Rs +510, unified Rs +440, oracle Rs +312, intramonth Rs +253, random_hold Rs +249, snake_abs_exit Rs +227, intraweek Rs +152, snake_abs_exit_conv Rs +149, benchmark_smallcap Rs +87, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -8, snake_abs_conv Rs -12, snake_anaconda Rs -148, nifty_calls Rs -203, snake_nonews Rs -222, snake_viper_wild Rs -233, snake Rs -238, snake_viper_tick Rs -357, gold Rs -563

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.