# Paper trading report

Updated 2026-12-04 14:43 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,024 | +13.51% | 0 | - | 236 |
| benchmark | 224,816 | +12.41% | 0 | - | 237 |
| intramonth | 215,755 | +7.88% | 0 | - | 235 |
| oracle | 212,950 | +6.47% | 0 | - | 233 |
| snake_abs_exit | 212,798 | +6.40% | 2 | 50% | 345 |
| random_hold | 211,112 | +5.56% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 210,072 | +5.04% | 3 | 67% | 414 |
| intraweek | 207,294 | +3.65% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,463 | +1.73% | 0 | - | 237 |
| snake_abs | 201,475 | +0.74% | 1 | 100% | 255 |
| snake_abs_conv | 201,283 | +0.64% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,566 | -1.22% | 19 | 42% | 3,269 |
| snake_anaconda | 193,452 | -3.27% | 3 | 33% | 374 |
| snake_viper_tick | 192,973 | -3.51% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,657 | -15.67% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,430 (-5.28%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,482 | +2.15% |
| snake_abs_exit_conv | +2,636 | +1.27% |
| snake_anaconda | +1,564 | +0.81% |
| snake_abs_conv | +1,311 | +0.66% |
| snake_abs | +1,300 | +0.65% |
| oracle | +960 | +0.45% |
| benchmark | +857 | +0.38% |
| unified | +183 | +0.08% |
| random_hold | +160 | +0.08% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intramonth | -272 | -0.13% |
| intraweek | -509 | -0.24% |
| benchmark_smallcap | -841 | -0.41% |
| gold | -1,726 | -1.01% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -4,556 | -2.31% |
| snake_viper_wild | -4,702 | -2.32% |

Average per day so far: unified Rs +575, benchmark Rs +528, intramonth Rs +335, snake_abs_exit Rs +291, oracle Rs +276, random_hold Rs +236, snake_abs_exit_conv Rs +229, intraweek Rs +155, benchmark_smallcap Rs +81, snake_abs Rs +33, snake_abs_conv Rs +29, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -62, snake_anaconda Rs -156, snake_viper_tick Rs -195, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -667

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.