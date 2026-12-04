# Paper trading report

Updated 2026-12-04 13:07 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,027 | +13.51% | 0 | - | 236 |
| benchmark | 224,357 | +12.18% | 0 | - | 237 |
| intramonth | 215,661 | +7.83% | 0 | - | 235 |
| snake_abs_exit | 213,639 | +6.82% | 2 | 50% | 345 |
| oracle | 212,828 | +6.41% | 0 | - | 233 |
| random_hold | 211,730 | +5.87% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 211,136 | +5.57% | 3 | 67% | 414 |
| intraweek | 207,875 | +3.94% | 45 | 51% | 4,937 |
| benchmark_smallcap | 202,757 | +1.38% | 0 | - | 237 |
| snake_abs | 201,973 | +0.99% | 1 | 100% | 255 |
| snake_abs_conv | 201,792 | +0.90% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,088 | -0.96% | 19 | 42% | 3,269 |
| snake_anaconda | 194,274 | -2.86% | 3 | 33% | 374 |
| snake_viper_tick | 193,482 | -3.26% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,789 | -15.61% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,439 (-5.28%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +5,323 | +2.56% |
| snake_abs_exit_conv | +3,700 | +1.78% |
| snake_anaconda | +2,387 | +1.24% |
| snake_abs_conv | +1,821 | +0.91% |
| snake_abs | +1,798 | +0.90% |
| oracle | +837 | +0.40% |
| random_hold | +778 | +0.37% |
| benchmark | +398 | +0.18% |
| unified | +185 | +0.08% |
| intraweek | +72 | +0.04% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intramonth | -366 | -0.17% |
| benchmark_smallcap | -1,547 | -0.76% |
| gold | -1,595 | -0.94% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -4,048 | -2.05% |
| snake_viper_wild | -4,180 | -2.07% |

Average per day so far: unified Rs +575, benchmark Rs +518, intramonth Rs +333, snake_abs_exit Rs +310, oracle Rs +273, snake_abs_exit_conv Rs +253, random_hold Rs +250, intraweek Rs +168, benchmark_smallcap Rs +64, snake_abs Rs +44, snake_abs_conv Rs +41, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -49, snake_anaconda Rs -136, snake_viper_tick Rs -181, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -664

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.