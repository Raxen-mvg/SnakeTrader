# Paper trading report

Updated 2026-11-30 10:56 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,652 | +13.33% | 0 | - | 236 |
| benchmark | 225,222 | +12.61% | 0 | - | 237 |
| intramonth | 214,185 | +7.09% | 0 | - | 235 |
| oracle | 213,457 | +6.73% | 0 | - | 233 |
| random_hold | 210,895 | +5.45% | 14 | 71% | 1,093 |
| snake_abs_exit_conv | 208,932 | +4.47% | 2 | 50% | 345 |
| snake_abs_exit | 207,898 | +3.95% | 2 | 50% | 345 |
| intraweek | 207,391 | +3.69% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,340 | +1.67% | 0 | - | 237 |
| snake_abs | 202,181 | +1.09% | 1 | 100% | 255 |
| snake_abs_conv | 202,027 | +1.01% | 1 | 100% | 255 |
| nifty_calls | 201,468 | +0.73% | 3 | 33% | 231 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,901 | -0.55% | 17 | 47% | 2,973 |
| snake_anaconda | 195,373 | -2.31% | 3 | 33% | 374 |
| snake_viper_tick | 194,178 | -2.91% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,775 | -15.11% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,504 (-4.75%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +6,046 | +3.13% |
| snake_viper_tick | +4,600 | +2.43% |
| snake_abs_exit | +3,604 | +1.76% |
| unified | +3,187 | +1.43% |
| intramonth | +3,023 | +1.43% |
| snake_abs_conv | +2,514 | +1.26% |
| snake_abs | +2,478 | +1.24% |
| snake_abs_exit_conv | +2,396 | +1.16% |
| snake_anaconda | +2,349 | +1.22% |
| benchmark_smallcap | +1,894 | +0.94% |
| oracle | +1,857 | +0.88% |
| benchmark | +1,782 | +0.80% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | -368 | -0.18% |
| random_hold | -471 | -0.22% |
| intraweek | -505 | -0.24% |
| gold | -855 | -0.50% |

Average per day so far: unified Rs +620, benchmark Rs +587, intramonth Rs +330, oracle Rs +313, random_hold Rs +253, snake_abs_exit_conv Rs +223, snake_abs_exit Rs +197, intraweek Rs +172, benchmark_smallcap Rs +86, snake_abs Rs +53, snake_abs_conv Rs +51, nifty_calls Rs +34, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -31, snake_anaconda Rs -122, snake_viper_tick Rs -182, snake_nonews Rs -270, snake Rs -289, gold Rs -703

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.