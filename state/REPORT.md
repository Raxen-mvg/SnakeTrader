# Paper trading report

Updated 2026-12-04 14:19 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,129 | +13.56% | 0 | - | 236 |
| benchmark | 224,801 | +12.40% | 0 | - | 237 |
| intramonth | 215,731 | +7.87% | 0 | - | 235 |
| oracle | 212,768 | +6.38% | 0 | - | 233 |
| snake_abs_exit | 212,721 | +6.36% | 2 | 50% | 345 |
| random_hold | 211,302 | +5.65% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 210,056 | +5.03% | 3 | 67% | 414 |
| intraweek | 207,372 | +3.69% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,116 | +1.56% | 0 | - | 237 |
| snake_abs | 201,493 | +0.75% | 1 | 100% | 255 |
| snake_abs_conv | 201,304 | +0.65% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 196,599 | -1.70% | 19 | 42% | 3,269 |
| snake_anaconda | 193,401 | -3.30% | 3 | 33% | 374 |
| snake_viper_tick | 192,038 | -3.98% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,723 | -15.64% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,392 (-5.30%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,405 | +2.12% |
| snake_abs_exit_conv | +2,620 | +1.26% |
| snake_anaconda | +1,514 | +0.79% |
| snake_abs_conv | +1,333 | +0.67% |
| snake_abs | +1,318 | +0.66% |
| benchmark | +842 | +0.38% |
| oracle | +778 | +0.37% |
| random_hold | +351 | +0.17% |
| unified | +288 | +0.13% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intramonth | -296 | -0.14% |
| intraweek | -431 | -0.21% |
| benchmark_smallcap | -1,188 | -0.58% |
| gold | -1,660 | -0.97% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -5,492 | -2.78% |
| snake_viper_wild | -5,668 | -2.80% |

Average per day so far: unified Rs +577, benchmark Rs +528, intramonth Rs +335, snake_abs_exit Rs +289, oracle Rs +272, random_hold Rs +240, snake_abs_exit_conv Rs +229, intraweek Rs +157, benchmark_smallcap Rs +72, snake_abs Rs +33, snake_abs_conv Rs +30, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -87, snake_anaconda Rs -157, snake_viper_tick Rs -221, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -665

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.