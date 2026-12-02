# Paper trading report

Updated 2026-12-02 09:28 IST. Model picks as of 2026-11-30. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,152 | +13.58% | 0 | - | 236 |
| benchmark | 224,112 | +12.06% | 0 | - | 237 |
| intramonth | 214,313 | +7.16% | 0 | - | 235 |
| oracle | 212,924 | +6.46% | 0 | - | 233 |
| random_hold | 212,718 | +6.36% | 15 | 73% | 1,219 |
| snake_abs_exit | 209,674 | +4.84% | 2 | 50% | 345 |
| intraweek | 208,838 | +4.42% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 208,831 | +4.42% | 3 | 67% | 385 |
| benchmark_smallcap | 204,461 | +2.23% | 0 | - | 237 |
| snake_viper_wild | 203,226 | +1.61% | 17 | 47% | 2,973 |
| snake_abs | 202,481 | +1.24% | 1 | 100% | 255 |
| snake_abs_conv | 202,308 | +1.15% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_tick | 198,465 | -0.77% | 16 | 44% | 2,768 |
| snake_anaconda | 193,984 | -3.01% | 3 | 33% | 374 |
| nifty_calls | 191,790 | -4.11% | 3 | 33% | 231 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 166,504 | -16.75% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,878 (-5.06%).

Profit on 2026-12-02:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,133 | +1.57% |
| snake_viper_tick | +3,094 | +1.58% |
| snake_abs_exit | +1,609 | +0.77% |
| snake_abs_exit_conv | +1,532 | +0.74% |
| snake_abs_conv | +1,379 | +0.69% |
| snake_abs | +1,348 | +0.67% |
| snake_anaconda | +1,334 | +0.69% |
| intramonth | +390 | +0.18% |
| unified | +371 | +0.16% |
| random_hold | +339 | +0.16% |
| intraweek | +76 | +0.04% |
| oracle | +65 | +0.03% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| benchmark_smallcap | -538 | -0.26% |
| gold | -2,203 | -1.31% |
| benchmark | -2,777 | -1.22% |
| nifty_calls | -14,294 | -6.94% |

Average per day so far: unified Rs +603, benchmark Rs +536, intramonth Rs +318, oracle Rs +287, random_hold Rs +283, snake_abs_exit Rs +230, snake_abs_exit_conv Rs +210, intraweek Rs +196, benchmark_smallcap Rs +109, snake_viper_wild Rs +87, snake_abs Rs +58, snake_abs_conv Rs +55, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_tick Rs -45, snake_anaconda Rs -150, nifty_calls Rs -182, snake_nonews Rs -258, snake Rs -276, gold Rs -744

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.