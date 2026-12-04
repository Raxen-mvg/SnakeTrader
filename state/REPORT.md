# Paper trading report

Updated 2026-12-04 13:19 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,046 | +13.52% | 0 | - | 236 |
| benchmark | 224,702 | +12.35% | 0 | - | 237 |
| intramonth | 215,826 | +7.91% | 0 | - | 235 |
| snake_abs_exit | 213,901 | +6.95% | 2 | 50% | 345 |
| oracle | 212,819 | +6.41% | 0 | - | 233 |
| random_hold | 211,701 | +5.85% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 210,944 | +5.47% | 3 | 67% | 414 |
| intraweek | 207,953 | +3.98% | 45 | 51% | 4,937 |
| benchmark_smallcap | 202,948 | +1.47% | 0 | - | 237 |
| snake_abs | 202,163 | +1.08% | 1 | 100% | 255 |
| snake_abs_conv | 201,983 | +0.99% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 196,846 | -1.58% | 19 | 42% | 3,269 |
| snake_anaconda | 194,726 | -2.64% | 3 | 33% | 374 |
| snake_viper_tick | 192,257 | -3.87% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,526 | -15.74% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,498 (-5.25%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +5,585 | +2.68% |
| snake_abs_exit_conv | +3,508 | +1.69% |
| snake_anaconda | +2,839 | +1.48% |
| snake_abs_conv | +2,012 | +1.01% |
| snake_abs | +1,988 | +0.99% |
| oracle | +829 | +0.39% |
| random_hold | +749 | +0.35% |
| benchmark | +742 | +0.33% |
| unified | +205 | +0.09% |
| intraweek | +150 | +0.07% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intramonth | -201 | -0.09% |
| benchmark_smallcap | -1,356 | -0.66% |
| gold | -1,858 | -1.09% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -5,272 | -2.67% |
| snake_viper_wild | -5,422 | -2.68% |

Average per day so far: unified Rs +575, benchmark Rs +526, intramonth Rs +337, snake_abs_exit Rs +316, oracle Rs +273, random_hold Rs +249, snake_abs_exit_conv Rs +249, intraweek Rs +169, benchmark_smallcap Rs +69, snake_abs Rs +48, snake_abs_conv Rs +45, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -81, snake_anaconda Rs -126, snake_viper_tick Rs -215, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -670

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.