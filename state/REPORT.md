# Paper trading report

Updated 2026-12-04 14:04 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,953 | +13.48% | 0 | - | 236 |
| benchmark | 224,931 | +12.47% | 0 | - | 237 |
| intramonth | 215,492 | +7.75% | 0 | - | 235 |
| snake_abs_exit | 213,074 | +6.54% | 2 | 50% | 345 |
| oracle | 212,700 | +6.35% | 0 | - | 233 |
| random_hold | 211,369 | +5.68% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 210,594 | +5.30% | 3 | 67% | 414 |
| intraweek | 207,327 | +3.66% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,262 | +1.63% | 0 | - | 237 |
| snake_abs | 201,874 | +0.94% | 1 | 100% | 255 |
| snake_abs_conv | 201,687 | +0.84% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 196,922 | -1.54% | 19 | 42% | 3,269 |
| snake_anaconda | 194,447 | -2.78% | 3 | 33% | 374 |
| snake_viper_tick | 192,359 | -3.82% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,265 | -15.37% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,357 (-5.32%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,758 | +2.28% |
| snake_abs_exit_conv | +3,158 | +1.52% |
| snake_anaconda | +2,559 | +1.33% |
| snake_abs_conv | +1,716 | +0.86% |
| snake_abs | +1,699 | +0.85% |
| benchmark | +972 | +0.43% |
| oracle | +710 | +0.34% |
| random_hold | +417 | +0.20% |
| unified | +112 | +0.05% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraweek | -476 | -0.23% |
| intramonth | -535 | -0.25% |
| benchmark_smallcap | -1,043 | -0.51% |
| gold | -1,118 | -0.66% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -5,171 | -2.62% |
| snake_viper_wild | -5,346 | -2.64% |

Average per day so far: unified Rs +573, benchmark Rs +530, intramonth Rs +330, snake_abs_exit Rs +297, oracle Rs +270, random_hold Rs +242, snake_abs_exit_conv Rs +241, intraweek Rs +156, benchmark_smallcap Rs +76, snake_abs Rs +42, snake_abs_conv Rs +38, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -79, snake_anaconda Rs -132, snake_viper_tick Rs -212, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -654

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.