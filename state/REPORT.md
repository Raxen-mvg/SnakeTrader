# Paper trading report

Updated 2026-12-04 12:34 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,856 | +13.43% | 0 | - | 236 |
| benchmark | 224,357 | +12.18% | 0 | - | 237 |
| intramonth | 215,692 | +7.85% | 0 | - | 235 |
| oracle | 212,580 | +6.29% | 0 | - | 233 |
| snake_abs_exit | 212,492 | +6.25% | 2 | 50% | 345 |
| random_hold | 211,795 | +5.90% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 209,966 | +4.98% | 3 | 67% | 414 |
| intraweek | 208,032 | +4.02% | 45 | 51% | 4,937 |
| benchmark_smallcap | 202,679 | +1.34% | 0 | - | 237 |
| snake_abs | 200,689 | +0.34% | 1 | 100% | 255 |
| snake_abs_conv | 200,504 | +0.25% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,751 | -0.62% | 19 | 42% | 3,269 |
| snake_viper_tick | 194,123 | -2.94% | 18 | 39% | 3,056 |
| snake_anaconda | 192,998 | -3.50% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,641 | -15.68% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,318 (-5.34%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,176 | +2.00% |
| snake_abs_exit_conv | +2,530 | +1.22% |
| snake_anaconda | +1,110 | +0.58% |
| random_hold | +843 | +0.40% |
| oracle | +590 | +0.28% |
| snake_abs_conv | +533 | +0.27% |
| snake_abs | +514 | +0.26% |
| benchmark | +398 | +0.18% |
| intraweek | +229 | +0.11% |
| unified | +15 | +0.01% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intramonth | -335 | -0.15% |
| benchmark_smallcap | -1,625 | -0.80% |
| gold | -1,743 | -1.02% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -3,407 | -1.73% |
| snake_viper_wild | -3,517 | -1.74% |

Average per day so far: unified Rs +571, benchmark Rs +518, intramonth Rs +334, snake_abs_exit Rs +284, oracle Rs +268, random_hold Rs +251, snake_abs_exit_conv Rs +227, intraweek Rs +171, benchmark_smallcap Rs +62, snake_abs Rs +15, snake_abs_conv Rs +11, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -32, snake_viper_tick Rs -163, snake_anaconda Rs -167, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -667

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.