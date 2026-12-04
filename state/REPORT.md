# Paper trading report

Updated 2026-12-04 12:55 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,198 | +13.60% | 0 | - | 236 |
| benchmark | 224,403 | +12.20% | 0 | - | 237 |
| intramonth | 215,907 | +7.95% | 0 | - | 235 |
| oracle | 212,550 | +6.28% | 0 | - | 233 |
| snake_abs_exit | 212,482 | +6.24% | 2 | 50% | 345 |
| random_hold | 211,747 | +5.87% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 209,709 | +4.85% | 3 | 67% | 414 |
| intraweek | 207,951 | +3.98% | 45 | 51% | 4,937 |
| benchmark_smallcap | 202,634 | +1.32% | 0 | - | 237 |
| snake_abs | 200,839 | +0.42% | 1 | 100% | 255 |
| snake_abs_conv | 200,656 | +0.33% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 196,909 | -1.54% | 19 | 42% | 3,269 |
| snake_anaconda | 193,144 | -3.43% | 3 | 33% | 374 |
| snake_viper_tick | 192,327 | -3.84% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,657 | -15.67% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,394 (-5.30%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,166 | +2.00% |
| snake_abs_exit_conv | +2,273 | +1.10% |
| snake_anaconda | +1,257 | +0.66% |
| random_hold | +796 | +0.38% |
| snake_abs_conv | +685 | +0.34% |
| snake_abs | +664 | +0.33% |
| oracle | +560 | +0.26% |
| benchmark | +444 | +0.20% |
| unified | +357 | +0.16% |
| intraweek | +148 | +0.07% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intramonth | -120 | -0.06% |
| benchmark_smallcap | -1,670 | -0.82% |
| gold | -1,726 | -1.01% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -5,202 | -2.63% |
| snake_viper_wild | -5,359 | -2.65% |

Average per day so far: unified Rs +579, benchmark Rs +519, intramonth Rs +338, snake_abs_exit Rs +284, oracle Rs +267, random_hold Rs +250, snake_abs_exit_conv Rs +221, intraweek Rs +169, benchmark_smallcap Rs +61, snake_abs Rs +19, snake_abs_conv Rs +15, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -79, snake_anaconda Rs -163, snake_viper_tick Rs -213, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -667

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.