# Paper trading report

Updated 2026-12-04 13:13 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,259 | +13.63% | 0 | - | 236 |
| benchmark | 224,809 | +12.40% | 0 | - | 237 |
| intramonth | 216,013 | +8.01% | 0 | - | 235 |
| snake_abs_exit | 213,875 | +6.94% | 2 | 50% | 345 |
| oracle | 213,087 | +6.54% | 0 | - | 233 |
| random_hold | 211,787 | +5.89% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 211,511 | +5.75% | 3 | 67% | 414 |
| intraweek | 207,987 | +3.99% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,149 | +1.57% | 0 | - | 237 |
| snake_abs | 202,169 | +1.08% | 1 | 100% | 255 |
| snake_abs_conv | 201,989 | +0.99% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,794 | -0.60% | 19 | 42% | 3,269 |
| snake_anaconda | 194,443 | -2.78% | 3 | 33% | 374 |
| snake_viper_tick | 194,173 | -2.91% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,756 | -15.62% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,667 (-5.17%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +5,560 | +2.67% |
| snake_abs_exit_conv | +4,075 | +1.96% |
| snake_anaconda | +2,556 | +1.33% |
| snake_abs_conv | +2,018 | +1.01% |
| snake_abs | +1,994 | +1.00% |
| oracle | +1,096 | +0.52% |
| benchmark | +849 | +0.38% |
| random_hold | +835 | +0.40% |
| unified | +417 | +0.18% |
| intraweek | +184 | +0.09% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intramonth | -14 | -0.01% |
| benchmark_smallcap | -1,155 | -0.56% |
| gold | -1,628 | -0.95% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -3,357 | -1.70% |
| snake_viper_wild | -3,473 | -1.72% |

Average per day so far: unified Rs +580, benchmark Rs +528, intramonth Rs +341, snake_abs_exit Rs +315, oracle Rs +278, snake_abs_exit_conv Rs +262, random_hold Rs +251, intraweek Rs +170, benchmark_smallcap Rs +73, snake_abs Rs +48, snake_abs_conv Rs +45, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -31, snake_anaconda Rs -132, snake_viper_tick Rs -162, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -665

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.