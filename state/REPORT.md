# Paper trading report

Updated 2026-12-04 13:04 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,091 | +13.54% | 0 | - | 236 |
| benchmark | 224,281 | +12.14% | 0 | - | 237 |
| intramonth | 215,699 | +7.85% | 0 | - | 235 |
| snake_abs_exit | 213,211 | +6.61% | 2 | 50% | 345 |
| oracle | 212,777 | +6.39% | 0 | - | 233 |
| random_hold | 211,727 | +5.86% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 210,387 | +5.19% | 3 | 67% | 414 |
| intraweek | 207,932 | +3.97% | 45 | 51% | 4,937 |
| benchmark_smallcap | 202,724 | +1.36% | 0 | - | 237 |
| snake_abs | 201,560 | +0.78% | 1 | 100% | 255 |
| snake_abs_conv | 201,377 | +0.69% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 196,943 | -1.53% | 19 | 42% | 3,269 |
| snake_anaconda | 193,859 | -3.07% | 3 | 33% | 374 |
| snake_viper_tick | 192,358 | -3.82% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,674 | -15.66% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,418 (-5.29%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,895 | +2.35% |
| snake_abs_exit_conv | +2,952 | +1.42% |
| snake_anaconda | +1,971 | +1.03% |
| snake_abs_conv | +1,406 | +0.70% |
| snake_abs | +1,385 | +0.69% |
| oracle | +787 | +0.37% |
| random_hold | +775 | +0.37% |
| benchmark | +321 | +0.14% |
| unified | +250 | +0.11% |
| intraweek | +129 | +0.06% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intramonth | -328 | -0.15% |
| benchmark_smallcap | -1,581 | -0.77% |
| gold | -1,710 | -1.00% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -5,172 | -2.62% |
| snake_viper_wild | -5,325 | -2.63% |

Average per day so far: unified Rs +576, benchmark Rs +517, intramonth Rs +334, snake_abs_exit Rs +300, oracle Rs +272, random_hold Rs +250, snake_abs_exit_conv Rs +236, intraweek Rs +169, benchmark_smallcap Rs +63, snake_abs Rs +35, snake_abs_conv Rs +31, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -78, snake_anaconda Rs -146, snake_viper_tick Rs -212, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -667

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.