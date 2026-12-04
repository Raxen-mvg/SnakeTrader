# Paper trading report

Updated 2026-12-04 15:30 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,167 | +13.58% | 0 | - | 236 |
| benchmark | 224,923 | +12.46% | 0 | - | 237 |
| intramonth | 216,088 | +8.04% | 0 | - | 235 |
| oracle | 213,255 | +6.63% | 0 | - | 233 |
| snake_abs_exit | 212,813 | +6.41% | 2 | 50% | 345 |
| random_hold | 210,968 | +5.48% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 210,620 | +5.31% | 3 | 67% | 414 |
| intraweek | 207,682 | +3.84% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,788 | +1.89% | 0 | - | 237 |
| snake_abs | 201,592 | +0.80% | 1 | 100% | 255 |
| snake_abs_conv | 201,404 | +0.70% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,238 | -0.88% | 19 | 42% | 3,269 |
| snake_viper_tick | 193,649 | -3.17% | 18 | 39% | 3,056 |
| snake_anaconda | 193,636 | -3.18% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,624 | -15.69% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,612 (-5.19%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,497 | +2.16% |
| snake_abs_exit_conv | +3,185 | +1.53% |
| snake_anaconda | +1,749 | +0.91% |
| snake_abs_conv | +1,433 | +0.72% |
| snake_abs | +1,417 | +0.71% |
| oracle | +1,265 | +0.60% |
| benchmark | +964 | +0.43% |
| unified | +326 | +0.14% |
| intramonth | +61 | +0.03% |
| random_hold | +16 | +0.01% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraweek | -121 | -0.06% |
| benchmark_smallcap | -516 | -0.25% |
| gold | -1,759 | -1.03% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -3,880 | -1.96% |
| snake_viper_wild | -4,030 | -1.99% |

Average per day so far: unified Rs +578, benchmark Rs +530, intramonth Rs +342, snake_abs_exit Rs +291, oracle Rs +282, snake_abs_exit_conv Rs +241, random_hold Rs +233, intraweek Rs +163, benchmark_smallcap Rs +88, snake_abs Rs +35, snake_abs_conv Rs +32, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -45, snake_anaconda Rs -152, snake_viper_tick Rs -176, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -668

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.