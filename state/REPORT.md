# Paper trading report

Updated 2026-12-04 11:55 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,207 | +13.10% | 0 | - | 236 |
| benchmark | 224,495 | +12.25% | 0 | - | 237 |
| intramonth | 215,229 | +7.62% | 0 | - | 235 |
| snake_abs_exit | 212,466 | +6.23% | 2 | 50% | 345 |
| oracle | 212,178 | +6.09% | 0 | - | 233 |
| random_hold | 211,666 | +5.83% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 209,651 | +4.83% | 3 | 67% | 414 |
| intraweek | 207,851 | +3.92% | 45 | 51% | 4,937 |
| benchmark_smallcap | 202,712 | +1.36% | 0 | - | 237 |
| snake_abs | 200,452 | +0.23% | 1 | 100% | 255 |
| snake_abs_conv | 200,262 | +0.13% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,893 | -0.55% | 19 | 42% | 3,269 |
| snake_viper_tick | 194,247 | -2.88% | 18 | 39% | 3,056 |
| snake_anaconda | 192,623 | -3.69% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,871 | -15.56% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,026 (-5.49%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,150 | +1.99% |
| snake_abs_exit_conv | +2,215 | +1.07% |
| snake_anaconda | +736 | +0.38% |
| random_hold | +715 | +0.34% |
| benchmark | +536 | +0.24% |
| snake_abs_conv | +291 | +0.14% |
| snake_abs | +277 | +0.14% |
| oracle | +188 | +0.09% |
| intraweek | +48 | +0.02% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| unified | -634 | -0.28% |
| intramonth | -798 | -0.37% |
| gold | -1,512 | -0.89% |
| benchmark_smallcap | -1,592 | -0.78% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -3,283 | -1.66% |
| snake_viper_wild | -3,374 | -1.67% |

Average per day so far: unified Rs +558, benchmark Rs +521, intramonth Rs +324, snake_abs_exit Rs +283, oracle Rs +259, random_hold Rs +248, snake_abs_exit_conv Rs +219, intraweek Rs +167, benchmark_smallcap Rs +63, snake_abs Rs +10, snake_abs_conv Rs +6, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -28, snake_viper_tick Rs -160, snake_anaconda Rs -176, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -662

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.