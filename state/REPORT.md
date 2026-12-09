# Paper trading report

Updated 2026-12-09 12:40 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,696 | +14.35% | 0 | - | 236 |
| benchmark | 226,767 | +13.38% | 0 | - | 237 |
| intramonth | 217,584 | +8.79% | 0 | - | 235 |
| oracle | 216,296 | +8.15% | 1 | 0% | 279 |
| random_hold | 213,165 | +6.58% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,461 | +5.73% | 2 | 50% | 345 |
| intraweek | 208,294 | +4.15% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,908 | +3.95% | 3 | 67% | 414 |
| benchmark_smallcap | 205,885 | +2.94% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,830 | -0.58% | 1 | 100% | 255 |
| snake_abs_conv | 198,642 | -0.68% | 1 | 100% | 255 |
| snake_viper_wild | 194,830 | -2.58% | 19 | 42% | 3,269 |
| snake_anaconda | 191,883 | -4.06% | 3 | 33% | 374 |
| snake_viper_tick | 190,290 | -4.86% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,438 | -13.78% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,403 (-4.30%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,157 | +0.56% |
| benchmark_smallcap | +998 | +0.49% |
| random_hold | +603 | +0.28% |
| snake_abs_exit | +431 | +0.20% |
| snake_abs_conv | +273 | +0.14% |
| snake_abs | +270 | +0.14% |
| snake_abs_exit_conv | +256 | +0.12% |
| intramonth | +48 | +0.02% |
| benchmark | +46 | +0.02% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| unified | -104 | -0.05% |
| snake_anaconda | -400 | -0.21% |
| oracle | -1,198 | -0.55% |
| gold | -1,249 | -0.72% |
| snake_viper_tick | -1,388 | -0.72% |
| snake_viper_wild | -1,430 | -0.73% |

Average per day so far: unified Rs +574, benchmark Rs +535, intramonth Rs +352, oracle Rs +326, random_hold Rs +263, snake_abs_exit Rs +244, snake_abs_exit_conv Rs +168, intraweek Rs +166, benchmark_smallcap Rs +128, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -24, snake_abs_conv Rs -29, snake_viper_wild Rs -123, snake_anaconda Rs -180, nifty_calls Rs -211, snake_nonews Rs -231, snake Rs -248, snake_viper_tick Rs -249, gold Rs -551

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.