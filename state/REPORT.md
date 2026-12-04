# Paper trading report

Updated 2026-12-04 14:16 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,169 | +13.58% | 0 | - | 236 |
| benchmark | 224,893 | +12.45% | 0 | - | 237 |
| intramonth | 215,788 | +7.89% | 0 | - | 235 |
| snake_abs_exit | 213,024 | +6.51% | 2 | 50% | 345 |
| oracle | 212,821 | +6.41% | 0 | - | 233 |
| random_hold | 211,448 | +5.72% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 210,683 | +5.34% | 3 | 67% | 414 |
| intraweek | 207,469 | +3.73% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,340 | +1.67% | 0 | - | 237 |
| snake_abs | 201,780 | +0.89% | 1 | 100% | 255 |
| snake_abs_conv | 201,592 | +0.80% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,496 | -1.25% | 19 | 42% | 3,269 |
| snake_anaconda | 193,722 | -3.14% | 3 | 33% | 374 |
| snake_viper_tick | 192,921 | -3.54% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,035 | -15.48% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,495 (-5.25%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,708 | +2.26% |
| snake_abs_exit_conv | +3,247 | +1.56% |
| snake_anaconda | +1,835 | +0.96% |
| snake_abs_conv | +1,621 | +0.81% |
| snake_abs | +1,605 | +0.80% |
| benchmark | +933 | +0.42% |
| oracle | +831 | +0.39% |
| random_hold | +497 | +0.23% |
| unified | +327 | +0.14% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intramonth | -239 | -0.11% |
| intraweek | -333 | -0.16% |
| benchmark_smallcap | -964 | -0.47% |
| gold | -1,348 | -0.79% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -4,609 | -2.33% |
| snake_viper_wild | -4,772 | -2.36% |

Average per day so far: unified Rs +578, benchmark Rs +530, intramonth Rs +336, snake_abs_exit Rs +296, oracle Rs +273, random_hold Rs +244, snake_abs_exit_conv Rs +243, intraweek Rs +159, benchmark_smallcap Rs +78, snake_abs Rs +40, snake_abs_conv Rs +36, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -64, snake_anaconda Rs -149, snake_viper_tick Rs -197, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -659

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.