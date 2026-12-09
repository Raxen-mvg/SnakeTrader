# Paper trading report

Updated 2026-12-09 14:34 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,554 | +14.28% | 0 | - | 236 |
| benchmark | 226,385 | +13.19% | 0 | - | 237 |
| intramonth | 217,488 | +8.74% | 0 | - | 235 |
| oracle | 216,404 | +8.20% | 1 | 0% | 279 |
| random_hold | 212,980 | +6.49% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,079 | +5.54% | 2 | 50% | 345 |
| intraweek | 208,407 | +4.20% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,505 | +3.75% | 3 | 67% | 414 |
| benchmark_smallcap | 206,019 | +3.01% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,033 | -0.48% | 1 | 100% | 255 |
| snake_abs_conv | 198,866 | -0.57% | 1 | 100% | 255 |
| snake_viper_wild | 194,593 | -2.70% | 19 | 42% | 3,269 |
| snake_anaconda | 191,837 | -4.08% | 3 | 33% | 374 |
| snake_viper_tick | 190,062 | -4.97% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,491 | -13.26% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,356 (-4.32%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,271 | +0.61% |
| benchmark_smallcap | +1,132 | +0.55% |
| snake_abs_conv | +498 | +0.25% |
| snake_abs | +473 | +0.24% |
| random_hold | +418 | +0.20% |
| snake_abs_exit | +49 | +0.02% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| intramonth | -48 | -0.02% |
| snake_abs_exit_conv | -147 | -0.07% |
| gold | -197 | -0.11% |
| unified | -246 | -0.11% |
| benchmark | -337 | -0.15% |
| snake_anaconda | -446 | -0.23% |
| oracle | -1,090 | -0.50% |
| snake_viper_tick | -1,616 | -0.84% |
| snake_viper_wild | -1,667 | -0.85% |

Average per day so far: unified Rs +571, benchmark Rs +528, intramonth Rs +350, oracle Rs +328, random_hold Rs +260, snake_abs_exit Rs +236, intraweek Rs +168, snake_abs_exit_conv Rs +160, benchmark_smallcap Rs +131, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -20, snake_abs_conv Rs -24, snake_viper_wild Rs -129, snake_anaconda Rs -181, nifty_calls Rs -211, snake_nonews Rs -231, snake Rs -248, snake_viper_tick Rs -255, gold Rs -530

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.