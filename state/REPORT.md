# Paper trading report

Updated 2026-12-09 12:46 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,676 | +14.34% | 0 | - | 236 |
| benchmark | 226,775 | +13.39% | 0 | - | 237 |
| intramonth | 217,519 | +8.76% | 0 | - | 235 |
| oracle | 216,222 | +8.11% | 1 | 0% | 279 |
| random_hold | 213,158 | +6.58% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,083 | +5.54% | 2 | 50% | 345 |
| intraweek | 208,338 | +4.17% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,664 | +3.83% | 3 | 67% | 414 |
| benchmark_smallcap | 205,918 | +2.96% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,686 | -0.66% | 1 | 100% | 255 |
| snake_abs_conv | 198,493 | -0.75% | 1 | 100% | 255 |
| snake_viper_wild | 194,469 | -2.77% | 19 | 42% | 3,269 |
| snake_anaconda | 191,734 | -4.13% | 3 | 33% | 374 |
| snake_viper_tick | 189,948 | -5.03% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,619 | -13.69% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,366 (-4.32%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,201 | +0.58% |
| benchmark_smallcap | +1,031 | +0.50% |
| random_hold | +596 | +0.28% |
| snake_abs | +126 | +0.06% |
| snake_abs_conv | +125 | +0.06% |
| benchmark | +54 | +0.02% |
| snake_abs_exit | +53 | +0.03% |
| snake_abs_exit_conv | +12 | +0.01% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| intramonth | -17 | -0.01% |
| unified | -124 | -0.05% |
| snake_anaconda | -550 | -0.29% |
| gold | -1,069 | -0.61% |
| oracle | -1,272 | -0.58% |
| snake_viper_tick | -1,730 | -0.90% |
| snake_viper_wild | -1,790 | -0.91% |

Average per day so far: unified Rs +574, benchmark Rs +535, intramonth Rs +350, oracle Rs +324, random_hold Rs +263, snake_abs_exit Rs +236, intraweek Rs +167, snake_abs_exit_conv Rs +163, benchmark_smallcap Rs +129, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -27, snake_abs_conv Rs -32, snake_viper_wild Rs -132, snake_anaconda Rs -184, nifty_calls Rs -211, snake_nonews Rs -231, snake Rs -248, snake_viper_tick Rs -258, gold Rs -548

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.