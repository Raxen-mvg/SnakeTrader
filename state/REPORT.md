# Paper trading report

Updated 2026-12-01 13:55 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,462 | +13.23% | 0 | - | 236 |
| benchmark | 225,948 | +12.97% | 0 | - | 237 |
| intramonth | 213,393 | +6.70% | 0 | - | 235 |
| oracle | 212,245 | +6.12% | 0 | - | 233 |
| random_hold | 211,359 | +5.68% | 15 | 73% | 1,219 |
| intraweek | 208,534 | +4.27% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,696 | +3.85% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,170 | +3.58% | 3 | 67% | 385 |
| benchmark_smallcap | 204,506 | +2.25% | 0 | - | 237 |
| nifty_calls | 200,883 | +0.44% | 3 | 33% | 231 |
| snake_abs | 200,571 | +0.29% | 1 | 100% | 255 |
| snake_abs_conv | 200,380 | +0.19% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,881 | -0.06% | 17 | 47% | 2,973 |
| snake_viper_tick | 195,169 | -2.42% | 16 | 44% | 2,768 |
| snake_anaconda | 192,644 | -3.68% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,180 | -15.91% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,436 (-5.28%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,251 | +2.17% |
| snake_viper_tick | +4,176 | +2.19% |
| snake_abs_exit | +3,697 | +1.81% |
| snake_abs_exit_conv | +1,988 | +0.97% |
| snake_abs | +1,723 | +0.87% |
| snake_abs_conv | +1,717 | +0.86% |
| benchmark_smallcap | +1,368 | +0.67% |
| snake_anaconda | +1,234 | +0.65% |
| random_hold | +820 | +0.39% |
| intraweek | +790 | +0.38% |
| unified | +296 | +0.13% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intramonth | -7 | -0.00% |
| gold | -214 | -0.13% |
| oracle | -351 | -0.17% |
| benchmark | -581 | -0.26% |
| nifty_calls | -6,633 | -3.20% |

Average per day so far: unified Rs +601, benchmark Rs +590, intramonth Rs +304, oracle Rs +278, random_hold Rs +258, intraweek Rs +194, snake_abs_exit Rs +188, snake_abs_exit_conv Rs +175, benchmark_smallcap Rs +113, nifty_calls Rs +20, snake_abs Rs +14, snake_abs_conv Rs +9, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -3, snake_viper_tick Rs -146, snake_anaconda Rs -189, snake_nonews Rs -264, snake Rs -282, gold Rs -723

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.