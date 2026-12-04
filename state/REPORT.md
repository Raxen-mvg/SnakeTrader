# Paper trading report

Updated 2026-12-04 14:13 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,087 | +13.54% | 0 | - | 236 |
| benchmark | 224,893 | +12.45% | 0 | - | 237 |
| intramonth | 215,647 | +7.82% | 0 | - | 235 |
| snake_abs_exit | 213,028 | +6.51% | 2 | 50% | 345 |
| oracle | 212,741 | +6.37% | 0 | - | 233 |
| random_hold | 211,466 | +5.73% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 210,378 | +5.19% | 3 | 67% | 414 |
| intraweek | 207,532 | +3.77% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,273 | +1.64% | 0 | - | 237 |
| snake_abs | 201,808 | +0.90% | 1 | 100% | 255 |
| snake_abs_conv | 201,619 | +0.81% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 196,467 | -1.77% | 19 | 42% | 3,269 |
| snake_anaconda | 194,313 | -2.84% | 3 | 33% | 374 |
| snake_viper_tick | 191,910 | -4.04% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,085 | -15.46% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,431 (-5.28%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,712 | +2.26% |
| snake_abs_exit_conv | +2,942 | +1.42% |
| snake_anaconda | +2,426 | +1.26% |
| snake_abs_conv | +1,648 | +0.82% |
| snake_abs | +1,633 | +0.82% |
| benchmark | +933 | +0.42% |
| oracle | +751 | +0.35% |
| random_hold | +514 | +0.24% |
| unified | +246 | +0.11% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraweek | -271 | -0.13% |
| intramonth | -379 | -0.18% |
| benchmark_smallcap | -1,031 | -0.51% |
| gold | -1,299 | -0.76% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -5,620 | -2.85% |
| snake_viper_wild | -5,801 | -2.87% |

Average per day so far: unified Rs +576, benchmark Rs +530, intramonth Rs +333, snake_abs_exit Rs +296, oracle Rs +271, random_hold Rs +244, snake_abs_exit_conv Rs +236, intraweek Rs +160, benchmark_smallcap Rs +76, snake_abs Rs +40, snake_abs_conv Rs +37, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -91, snake_anaconda Rs -135, nifty_calls Rs -224, snake_viper_tick Rs -225, snake_nonews Rs -246, snake Rs -264, gold Rs -658

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.