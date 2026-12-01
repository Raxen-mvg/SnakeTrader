# Paper trading report

Updated 2026-12-01 13:46 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,349 | +13.17% | 0 | - | 236 |
| benchmark | 226,117 | +13.06% | 0 | - | 237 |
| intramonth | 213,329 | +6.67% | 0 | - | 235 |
| oracle | 212,216 | +6.11% | 0 | - | 233 |
| random_hold | 211,646 | +5.82% | 15 | 73% | 1,219 |
| intraweek | 208,660 | +4.33% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,325 | +3.66% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,946 | +3.47% | 3 | 67% | 385 |
| benchmark_smallcap | 204,618 | +2.31% | 0 | - | 237 |
| nifty_calls | 201,910 | +0.95% | 3 | 33% | 231 |
| snake_abs | 200,452 | +0.23% | 1 | 100% | 255 |
| snake_abs_conv | 200,260 | +0.13% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,666 | -0.17% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,960 | -2.52% | 16 | 44% | 2,768 |
| snake_anaconda | 192,495 | -3.75% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,032 | -15.98% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,533 (-5.23%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,035 | +2.06% |
| snake_viper_tick | +3,967 | +2.08% |
| snake_abs_exit | +3,326 | +1.63% |
| snake_abs_exit_conv | +1,763 | +0.86% |
| snake_abs | +1,605 | +0.81% |
| snake_abs_conv | +1,598 | +0.80% |
| benchmark_smallcap | +1,480 | +0.73% |
| random_hold | +1,106 | +0.53% |
| snake_anaconda | +1,085 | +0.57% |
| intraweek | +917 | +0.44% |
| unified | +183 | +0.08% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intramonth | -71 | -0.03% |
| gold | -362 | -0.21% |
| oracle | -380 | -0.18% |
| benchmark | -413 | -0.18% |
| nifty_calls | -5,606 | -2.70% |

Average per day so far: unified Rs +599, benchmark Rs +594, intramonth Rs +303, oracle Rs +278, random_hold Rs +265, intraweek Rs +197, snake_abs_exit Rs +179, snake_abs_exit_conv Rs +169, benchmark_smallcap Rs +115, nifty_calls Rs +43, snake_abs Rs +11, snake_abs_conv Rs +6, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -9, snake_viper_tick Rs -153, snake_anaconda Rs -192, snake_nonews Rs -264, snake Rs -282, gold Rs -727

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.